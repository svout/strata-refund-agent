# Архітектура

Один застосунок на Python і один фоновий процес зі спільною базою Postgres. Цього досить для MVP і просто запустити локально.

```mermaid
flowchart TD
  F[Форма клієнта] --> API[FastAPI]
  API --> DB[(PostgreSQL)]
  W[Фоновий процес] --> DB
  W --> LLM[LanguageModel]
  W --> O[OrderSource]
  W --> P[PaymentProvider / Stripe]
  W --> M[MessageSender]
  W --> G[PolicyGate]
  S[Екран працівника] --> API
  SW[Webhook Stripe] --> API
```

## Структура репозиторію

```
src/refund_agent/
  domain/        стани, гроші, причини, події (без зовнішніх залежностей)
  policy/        evaluate() і завантаження політики
  ports/         інтерфейси
  adapters/      stripe, claude, email, підставні реалізації
  services/      сценарії: прийняти, зібрати факти, вирішити, виконати
  web/           API, форма, екран працівника, webhook
  worker/        обробка outbox і звірка
migrations/
tests/
```

`domain` і `policy` не імпортують нічого з `adapters`, `web` чи `worker`.

## Інтерфейси

```python
class PaymentProvider(Protocol):
    def get_payment(self, payment_ref: str) -> PaymentFacts: ...
    def find_refund(self, payment_ref: str, request_id: UUID) -> RefundResult | None: ...
    def create_refund(self, payment_ref: str, amount: Money, request_id: UUID, key: str) -> RefundResult: ...

class OrderSource(Protocol):
    def find_order(self, order_ref: str) -> OrderFacts | None: ...

class LanguageModel(Protocol):
    def classify(self, text: str) -> Classification: ...   # request_type, summary
    def draft(self, template: MessageTemplate, context: DraftContext) -> str: ...

class MessageSender(Protocol):
    def send(self, message: OutgoingMessage, key: str) -> SendResult: ...

class PolicyGate(Protocol):
    def evaluate(self, facts: RefundFacts) -> PolicyDecision: ...
```

`LanguageModel` не отримує доступу до `PaymentProvider`. У моделі немає інструмента, який повертає гроші.

Підставна платіжна система має зберігати стан у базі. Якщо вона забуває повернення після перезапуску, тест на подвійну виплату нічого не доводить.

## Зв'язок зі Strata

`PolicyGate` у MVP реалізовано локально. За нотатками проєкту від 25.10.2026, рушій політик у шлюзі Strata ще не існував, тому від нього не залежимо. Коли API шлюзу з'явиться, додамо другу реалізацію цього інтерфейсу. Код із репозиторію `svout/strata` сюди не копіюємо без згоди Івана.

## Дані

| Таблиця | Головні поля | Обмеження |
| --- | --- | --- |
| `refund_requests` | `id`, `order_ref`, `payment_ref`, `customer_ref`, `state`, `request_type`, `customer_text`, `version` | Один незавершений запит на `payment_ref` (частковий унікальний індекс) |
| `fact_snapshots` | `id`, `request_id`, `facts` (jsonb), `collected_at` | Лише додавання |
| `decisions` | `id`, `request_id`, `actor`, `outcome`, `reason_code`, `comment`, `snapshot_id`, `policy_version`, `amount_minor`, `currency` | Лише додавання |
| `refunds` | `id`, `request_id`, `decision_id`, `provider_refund_id`, `amount_minor`, `currency`, `status` | Унікальні `request_id`, `decision_id`, `provider_refund_id` |
| `messages` | `id`, `request_id`, `kind`, `trigger_id`, `body`, `status` | Унікальні `request_id` + `kind` + `trigger_id` |
| `outbox` | `id`, `kind`, `payload`, `available_at`, `attempts`, `done_at` | Взяття через `FOR UPDATE SKIP LOCKED` |
| `provider_events` | `event_id`, `type`, `payload`, `processed_at` | Унікальний `event_id` |
| `audit_events` | `id`, `request_id`, `type`, `actor`, `data`, `prev_hash`, `hash` | Роль застосунку має лише INSERT і SELECT |

- Рішення фіксуємо умовним оновленням за `state` і `version`. Якщо рядків змінено 0, хтось уже вирішив.
- `trigger_id` у `messages` показує, яка подія викликала лист. Тому друге уточнення чи повторна відмова після оскарження надсилаються, а дублікат тієї самої події ні.
- Ліміти на клієнта і день рахуємо в тій самій транзакції, що й автоматичне рішення, під блокуванням. Інакше два паралельні запити обійдуть ліміт.
- Хеш події рахуємо від її канонічного JSON разом із `prev_hash`. Додавання в ланцюжок іде послідовно.

## Stripe

Факти нижче звірено з документацією 31.12.2026. Перед розробкою перевір ще раз.

- Повернення йде лише на початковий спосіб оплати. Часткових може бути кілька, але сума не перевищує початковий платіж.
- Клієнт бачить гроші приблизно через 5–10 робочих днів. Комісія за початковий платіж не повертається.
- Статуси: `pending`, `requires_action`, `succeeded`, `failed`, `canceled`.
- Події: `refund.created`, `refund.updated`, `refund.failed`. Їхній порядок не гарантовано, тому для кожної події читай поточний стан повернення.
- За браку коштів на балансі повернення на картку лишається `pending`.

Відповідність статусів:

| Stripe | Наш стан |
| --- | --- |
| `pending`, `requires_action` | `refund_pending` |
| `succeeded` | `refunded` |
| `failed`, `canceled` | `refund_failed` |

**Ключ ідемпотентності:** `refund:{request_id}`. Stripe зберігає ключі обмежений час, тому головний захист при пізньому повторі: пошук повернення за `metadata.refund_request_id` плюс унікальність у нашій базі.

**Ключ API:** обмежений тестовий ключ із доступом лише до потрібних ресурсів. Ключ, позначений у Stripe як агентський, за замовчуванням зупинить повернення з помилкою `approval_required`, і буде два схвалення поспіль. У MVP використовуємо звичайний обмежений ключ. Якщо `approval_required` все ж прийде, запит переходить у `blocked` з причиною `provider_approval_required`.

**Webhook:** перевіряй підпис, зберігай `event_id`, швидко відповідай, обробляй у фоні.

Документація: [Refunds](https://docs.stripe.com/refunds), [Idempotent requests](https://docs.stripe.com/api/idempotent_requests), [Approvals](https://docs.stripe.com/account/approvals.md), [Disputes](https://docs.stripe.com/disputes/how-disputes-work), [Restricted keys](https://docs.stripe.com/keys/restricted-api-keys).

## Мовна модель

- Claude API за інтерфейсом `LanguageModel`. Назва моделі лежить у `LLM_MODEL`.
- `classify` повертає лише тип зі списку і короткий переказ. Відповідь перевіряємо за схемою. Невірна відповідь двічі поспіль дає тип `unknown`, а не помилку.
- Модель недоступна: тип `unknown`, запит іде працівнику. Повідомлення беремо з шаблону.
- `draft` змінює лише дозволене поле пояснення в шаблоні. Суму, терміни і статус підставляє код.
