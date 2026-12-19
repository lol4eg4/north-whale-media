# Лид-магнит 3. Funnel Audit Template (EN)

Черновик 19 декабря 2026, для [С-14](../../roadmap/packaging-sprint.md). Основа — CSV «30-enquiry audit» с сайта (колонки сохранены). Добавлены: инструкция, формулы итогов и разбор результата. Формат — Google Sheets (копия по ссылке) + CSV; страница и письмо — ниже.

---

## Страница

**Title:** Funnel Audit Template — trace your last 30 enquiries
**Subtitle:** Find out where enquiries turn into sales — and where they disappear. One spreadsheet, about an hour.

> Most businesses know how many enquiries they get and how many sales they close. Very few know what happens in between. This template walks your last 30 enquiries through every step from first message to payment, so you can see exactly where buyers drop out.

[Get the template] → форма (First name, Work email, Company) → [квиз](../quiz-and-nurture.md#1-квиз-6-вопросов).

---

## Лист 1. How to use it

1. **Pick your last 30 enquiries** — from any channel: forms, calls, WhatsApp, email, walk-ins. Don't filter them; the bad ones matter too.
2. **Fill in one row per enquiry.** If you don't know an answer, write "unknown" — that's a finding in itself.
3. **Read the summary tab.** It calculates your conversion at each step and the profit you lost.
4. **Pick one step to fix** — the one with the biggest drop that you can change in the next two weeks.

Time needed: about an hour if your CRM is up to date; longer if you need to check inboxes and phones — which is useful to know too.

## Лист 2. Enquiries (30 строк)

Колонки (как в CSV на сайте) и что в них писать:

- **Enquiry ID** — 1 to 30
- **Date** — when the enquiry arrived
- **Source** — where it came from (Google, Instagram, referral, WhatsApp…)
- **Market** — UAE, Saudi Arabia, other
- **First question** — what the buyer asked, in their words
- **Valid enquiry** — Yes / No (No = spam, wrong market, job seekers)
- **Minutes to first reply** — from enquiry to first human reply; outside working hours counts too
- **Question answered** — Yes / No — did the first reply actually answer what they asked?
- **Call booked** — Yes / No
- **Call attended** — Yes / No
- **Sale** — Yes / No
- **Gross profit USD** — if sold
- **Reason lost** — in a few words, if known
- **Next action** — what should happen with this enquiry now
- **Owner** — who is responsible

## Лист 3. Summary (формулы)

- Valid enquiries: `COUNTIF(Valid,"Yes")`
- Median minutes to first reply (valid only)
- Share replied within 5 minutes / within 1 hour / after 24 hours
- Question answered: share of valid enquiries
- Booked: `Call booked = Yes / valid`
- Attended: `Call attended = Yes / Call booked = Yes`
- Closed: `Sale = Yes / Call attended = Yes`
- Overall: `Sale = Yes / valid`
- Average gross profit per sale: `AVERAGEIF(Sale,"Yes",Gross profit)`
- **Lost profit estimate** — for each step: enquiries lost at that step × overall close rate after it × average gross profit per sale. Подпись: "An estimate, not a promise: it assumes lost enquiries would have behaved like the ones you kept."
- Top 3 reasons lost: частота по колонке Reason lost
- Unknowns: count of "unknown" per column

## Лист 4. What your results mean

Без отраслевых норм: сравниваем шаги между собой.

- **Many "unknown" answers** → the first fix is measurement. Give every enquiry an owner and a status in one place.
- **Slow first replies** → buyers often contact several companies; the first useful reply has an advantage. Test faster replies for two weeks and compare the booked rate.
- **Replies that don't answer the question** → write answers to your five most common first questions and use them.
- **Booked but not attended** → send a reminder on the channel the buyer used, a few hours before.
- **Attended but not closed** → look at "Reason lost". Price, timing, trust and fit need different fixes.
- **Biggest drop** → that's your weakest step. Fix one step at a time and re-run the audit on the next 30 enquiries.

---

## Письмо с шаблоном

**Subject:** Your Funnel Audit Template

> Hi [First name],
>
> Here's your template: [Google Sheets copy link] (or [CSV]).
>
> Tip: start with "Minutes to first reply". It's the column most teams are surprised by.
>
> When you're done, if you'd like a second pair of eyes on the results, book a free 45-minute Growth Session: [link]
>
> [Sender name], North Whale Media
