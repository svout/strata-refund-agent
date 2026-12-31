# Повідомлення клієнту

Тексти англійською, бо перший ринок: Велика Британія. Значення в дужках підставляє код. Модель може змінити лише `{explanation}`.

| `kind` | Коли надсилаємо |
| --- | --- |
| `received` | Запит створено |
| `needs_info` | Перехід у `needs_info` |
| `refund_submitted` | Stripe прийняв повернення (`refund_pending` або одразу `refunded`) |
| `declined` | Працівник відмовив |
| `refund_failed` | Повернення не пройшло |

У станах `blocked` і `unknown` автоматичного листа немає. Якщо справа затягується, пише працівник.

## received

> **Subject:** We've got your refund request
>
> Hi,
>
> Thanks for getting in touch about order {order_ref}. We're looking into your request and will reply by {reply_by}.
>
> {store_name}

## needs_info

> **Subject:** One more detail for your refund request
>
> Hi,
>
> To carry on with your request, we need one more thing: {question}
>
> Just reply to this email and we'll pick it up from there.
>
> {store_name}

Не пиши, чи існує замовлення, доки клієнта не підтверджено.

## refund_submitted

> **Subject:** Your refund is on its way
>
> Hi {first_name},
>
> We've issued a refund of {amount} for order {order_ref}. It will go back to the payment method you used, and usually shows up within 5 to 10 business days, depending on your bank.
>
> If you don't see it by {check_date}, reply to this email and we'll look into it.
>
> {store_name}

## declined

> **Subject:** An update on your refund request
>
> Hi {first_name},
>
> We've reviewed your request for order {order_ref}, and we're not able to offer a refund this time. {explanation}
>
> If we've missed something, reply to this email with any details you'd like us to consider, and a member of our team will take another look. This doesn't affect your statutory rights.
>
> {store_name}

`{explanation}` спирається на причину, яку обрав працівник. Він бачить і може змінити текст до надсилання.

| Код причини | Основа пояснення |
| --- | --- |
| `outside_policy` | Запит не відповідає конкретному пункту політики магазину |
| `item_not_received_back` | Товар ще не надійшов назад |
| `evidence_insufficient` | Чого саме не вистачає для рішення |
| `excluded_item` | Товар належить до винятків, назвати якого |
| `other` | Пояснення пише працівник |

Підозру в шахрайстві клієнту не пишемо. Такий запит веде працівник особисто.

## refund_failed

> **Subject:** We need to send your refund another way
>
> Hi {first_name},
>
> Your bank couldn't accept the refund of {amount} for order {order_ref}. We still owe you this money, and a member of our team will contact you to arrange another way to return it.
>
> Please don't send card or bank details by email.
>
> {store_name}

## Правила тексту

- Назви суму, замовлення і наступний крок.
- Не обіцяй точну дату зарахування: її визначає банк.
- Не звинувачуй клієнта і не згадуй внутрішні оцінки ризику.
- Один результат дає один лист. Повтор обробки не надсилає його вдруге.
