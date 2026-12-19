# Квиз, страница благодарности и nurture-цепочки (EN)

Черновик 19 декабря 2026. Тексты для С-12 (запись), С-14 (лид-магниты) и nurture из [пайплайна сессии](../sales/growth-session-pipeline.md). Квиз проверяет [квалификацию ICP](../strategy/market-icp.md#квалификация-все-пункты-обязательны-кроме-отмеченных). Собирает на сайте и в CRM — CTO; правила ниже — для него.

---

## 1. Квиз: 6 вопросов

Показывается после формы лид-магнита и на кнопке «Get a free Growth Session». Заголовок и вопросы — для клиента.

**Title:** Is a Growth Session right for you?
**Subtitle:** Six quick questions so we can prepare — about one minute.

**Q1. What is your company's annual revenue?**
- Under $500K
- $500K–$1M
- $1M–$5M
- $5M–$20M
- Over $20M
- We're a software company that has raised $2M+

**Q2. What does your business do?**
- Real estate (developer or agency)
- Fintech
- SaaS or AI (B2B)
- E-commerce or D2C
- Beauty, health or clinics
- Education or other consumer services
- Other: [text]

**Q3. Which market matters most right now?**
- UAE
- Saudi Arabia
- Both
- Another GCC country
- We're planning to enter the region

**Q4. What do you spend on marketing each month?**
- Under $5K
- $5K–$10K
- $10K–$30K
- Over $30K
- Nothing yet, but we're ready to invest

**Q5. What is your role?**
- Founder or owner
- CEO / Managing director
- CMO / Head of marketing or growth
- Other C-level
- Manager or specialist

**Q6. What's the one result you want to change in the next 3–12 months?** [text, 1–2 sentences]

Плюс два поля, если их не было в форме: **How long have you been selling?** (Less than a year / 1–3 years / 3+ years) и **WhatsApp number** (optional, for reminders).

### Правила (для CTO; клиент их не видит)

**SQL — прошёл**, если все условия выполнены:

- Q1: $1M–$5M, $5M–$20M, или «raised $2M+» при продажах 1+ год;
- Q4: $10K–$30K, Over $30K или «ready to invest»;
- Q5: Founder, CEO, CMO/Head или Other C-level;
- продажи 1+ год.

**Ручная проверка** (менеджер решает за 2 часа): Q1 = Over $20M; Q1 = $500K–$1M при Q4 ≥ $10K; Q3 = Another GCC; Q4 = $5K–$10K.

**Nurture** — всё остальное. Средний чек и LTV (пункт 5 квалификации) квиз не спрашивает — проверяем на сессии.

Все ответы и результат — в CRM; источник (UTM, лид-магнит, видео) — в поле «источник».

### Экран результата

**Прошёл:**
> **You're a good fit for a Growth Session.**
> Pick a time that suits you — 45 minutes with a co-founder of North Whale Media. You'll leave with a one-page summary of our team's recommendations.
> [calendar]

**Ручная проверка:**
> **Thanks — we'll be in touch within 2 working hours** (Monday–Friday, Gulf Standard Time) to find the right next step. In the meantime, your [lead magnet] is on its way to your inbox.

**Не прошёл:**
> **Thanks — your [lead magnet] is on its way.**
> A Growth Session works best for companies with $1M+ in revenue and an active marketing budget. Until then, we'll send you one practical idea a week from our work in the UAE and Saudi Arabia. You can unsubscribe any time.

---

## 2. Страница благодарности (после лид-магнита)

> **Your [lead magnet name] is on its way.**
> Check your inbox in the next few minutes (and your spam folder, just in case).
>
> [video, 60–90 seconds — сценарий ниже]
>
> **Want to go through your numbers with us?**
> Book a free 45-minute Growth Session with a co-founder. You'll leave with a one-page summary of our team's recommendations — what to fix first, who owns it and how to measure it.
> [Book a Growth Session]

### Сценарий видео на странице благодарности (60–90 секунд, Roman или Shan)

> "Hi, I'm [name], [role] at North Whale Media. Your [lead magnet] is in your inbox. Here's how to get the most out of it: [one sentence — e.g. 'fill in your five numbers first, then read section 3'].
> Most businesses we look at don't have a traffic problem or a conversion problem — they have one multiplier holding the other three back. The [lead magnet] will help you find yours.
> If you'd like to go through it with us, book a Growth Session below. It's 45 minutes, it's free, and you'll leave with a one-page summary of what we'd fix first. See you there."

---

## 3. Письма после лид-магнита (всем, сразу)

**Subject:** Your [lead magnet name]

> Hi [First name],
>
> Here's your [lead magnet name]: [link]
>
> One tip: [short how-to-use tip for this lead magnet].
>
> If you'd rather go through your numbers with someone, book a free 45-minute Growth Session: [link]
>
> [Sender name]
> North Whale Media

---

## 4. Nurture-цепочка (не прошли квиз или «не сейчас»)

Цель — польза, доверие и возврат на сессию, когда бизнес дорастёт. 1 письмо в неделю 6 недель, дальше — новое видео недели. WhatsApp — только тем, кто оставил номер и согласие; не чаще раза в 2 недели.

Каждое письмо: одна мысль, один пример без выдуманных цифр, одна ссылка.

**Week 1. Subject: The four numbers behind every revenue line**
> Every business grows through four multipliers: traffic, conversion, average order value and lifetime value. Revenue = Traffic × Conversion × Order value × Lifetime value. When growth stalls, it's usually one of them holding the others back — and spending more on traffic won't fix a conversion problem. This week, try writing down your four numbers for last month. Estimates are fine. Which one would you least like a competitor to see? That's usually the one to start with.
> [Growth Formula Calculator]

**Week 2. Subject: How fast do you reply to a new enquiry?**
> Speed of first reply is one of the cheapest things to fix in a sales funnel. Take your last 30 enquiries and note how many minutes passed before someone replied. Our free audit template does this in a spreadsheet: [Funnel Audit Template]

**Week 3. Subject: UAE or Saudi Arabia first?**
> If you're choosing between the two, don't decide on market size alone. Decide what a fair first test looks like in each: the same offer, a fixed budget, the same time window and one metric. [brief: UAE or Saudi Arabia? Design a fair first test]

**Week 4. Subject: [New video title]**
> This week on our channel: [one-sentence summary]. [YouTube link]

**Week 5. Subject: Where your leads go after the form**
> [link to brief: 100 leads. Where did the other 88 go?] — a short walkthrough of where enquiries disappear between the form and the sale, and how to check your own.

**Week 6. Subject: Ready to go through your numbers?**
> If your business is at $1M+ in revenue and you're investing in growth, a Growth Session is the fastest way to find your constraint. 45 minutes with a co-founder, a one-page summary of our recommendations, no obligation. [Book]
> If it's not the right time, you'll keep getting one idea a week. Reply any time — a person reads every reply.

**WhatsApp (раз в 2 недели, коротко):**
> Hi [First name], [Sender name] from North Whale Media. New this week: [video / brief title] — [link]. Reply STOP to stop these messages.

---

## 5. Тексты для правил CRM

- Новый SQL → задача менеджеру «связаться за 2 часа» + автоматическое письмо-подтверждение брони ([тексты](../sales/growth-session-script.md#до-сессии)).
- Ручная проверка → задача менеджеру, ответ — одно из двух: приглашение на сессию или nurture-письмо «Thanks — here's what we'd suggest instead» со ссылкой на лид-магнит.
- Nurture → цепочка выше; при ответе на любое письмо — задача менеджеру.
