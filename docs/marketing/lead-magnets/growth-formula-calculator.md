# Лид-магнит 2. Growth Formula Calculator (EN)

Черновик 19 декабря 2026, для [С-14](../../roadmap/packaging-sprint.md) и С-09. Тот же расчёт, что в [калькуляторе сессии](../../sales/growth-session-script.md#калькулятор-карты-потерь-формулы), но для самостоятельного заполнения на сайте. Собирает CTO (страница на сайте) или продакт (Google Sheets по ссылке). Заодно квалифицирует лид: введённые цифры идут в CRM.

Без отраслевых бенчмарков: «реалистичный уровень» задаёт сам пользователь. Если продакт добавит проверенный источник бенчмарков — подсказки можно добавить позже.

---

## Страница

**Title:** Growth Formula Calculator
**Subtitle:** Find the one number holding your revenue back — and what it costs you each month.

**Intro:**
> Revenue = Traffic × Conversion × Average order value × Lifetime value.
> Most businesses try to grow by adding traffic. But if one of the other three multipliers is weak, more traffic just makes an expensive problem bigger. Enter five numbers from a typical month. Estimates are fine.

### Шаг 1. Your numbers today

- **Leads or enquiries per month** — `L` — "How many people contact you, sign up or start a purchase in a typical month?"
- **Conversion to customer (%)** — `CR` — "Out of 100 of them, how many become paying customers?"
- **Average first order (USD)** — `AOV` — "What does a new customer typically pay on their first purchase?"
- **Purchases per customer over their lifetime** — `F` — "1 if customers usually buy once. 3 if they typically buy three times."
- **Marketing and sales spend per month (USD)** — `M` — "Ads, agency fees, sales salaries — roughly."

### Шаг 2. Your formula (рассчитывается сразу)

- New customers per month: `C = L × CR`
- Revenue from this month's new customers, over their lifetime: `R = C × AOV × F`
- Cost to win a customer: `CAC = M / C`
- Lifetime value of a customer: `LTV = AOV × F`
- LTV to CAC ratio: `LTV / CAC`

Подписи к результату:

- "**For every $1 you spend to win a customer, they bring back $[LTV/CAC] over their lifetime.**"
- Если `LTV / CAC < 1`: "You're currently paying more to win a customer than they bring in. Fixing this comes before scaling."
- Если `C = 0` или пусто: "We need conversion and leads to calculate this — estimates are fine."

### Шаг 3. What if one number moved?

> "Pick the one number you think is weakest, and enter a level you believe is realistic — for example, your best month or a target you've already set."

Пользователь выбирает множитель (Leads / Conversion / Order value / Purchases per customer) и вводит новый уровень. Остальные — как сегодня.

- `R_new` — та же формула с новым значением
- **Monthly gap:** `ΔR = R_new − R`
- **Yearly gap:** `ΔR × 12`
- Для Leads дополнительно: "At your current cost per lead ($`M / L`), the extra leads would cost about $`(M / L) × ΔL` a month." — чтобы рост трафика не выглядел бесплатным.

Результат крупно:
> **Closing this gap is worth about $[ΔR] a month — around $[ΔR × 12] a year.**

Подсказка, какой множитель сравнить (без бенчмарков): показать все четыре варианта «+10% к одному множителю» рядом — "If each number improved by 10% on its own…" Так видно, что при умножении +10% к любому множителю даёт +10% выручки, а разница — в том, какой из них дешевле сдвинуть. Подпись: "They all add the same 10%. The question is which one is cheapest for you to move — that's what a Growth Session is for."

### Шаг 4. Get your results

Форма: First name, Work email, Company, Website — "We'll email you your results and a short guide on what to do with them."

Дальше — [квиз](../quiz-and-nurture.md#1-квиз-6-вопросов) и страница благодарности.

---

## Письмо с результатами

**Subject:** Your Growth Formula results

> Hi [First name],
>
> Here are your numbers:
> - [L] leads × [CR]% conversion × $[AOV] × [F] purchases = **$[R]** in lifetime revenue from each month's new customers
> - Cost to win a customer: **$[CAC]**; lifetime value: **$[LTV]** (ratio [LTV/CAC])
> - If [multiplier] moved to [new level]: **+$[ΔR] a month**
>
> **What to do next**
> 1. Check the number you're least sure of. Most gaps we see start with a number nobody measures.
> 2. Pick one change that would move your weakest multiplier, and decide how you'll measure it before you start.
> 3. Review the result after one full sales cycle.
>
> If you'd like to go through it with us, book a free 45-minute Growth Session: [link]
>
> [Sender name], North Whale Media

---

## Для CRM

Сохранять все 5 входов, выбранный множитель, новый уровень, ΔR. Эти же цифры — форма «5 цифр» перед сессией: если лид бронирует, повторно не спрашиваем.
