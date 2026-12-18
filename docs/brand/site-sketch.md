# Набросок сайта northwhalemedia.netlify.app — как есть

Снято 18 декабря 2026 с https://northwhalemedia.netlify.app/ (HTML, CSS и скрипты страницы). Сайт не менялся. Всё ниже — описание того, что там есть, без оценок; расхождения с документом владельца вынесены в [packaging-todo.md](packaging-todo.md).

## Общее

| Поле | Как на сайте |
|---|---|
| Заголовок страницы | North Whale Media — Growth Partner for $1M+ Businesses |
| Описание (meta) | North Whale Media is a growth partner for $1M+ businesses. Bring a challenge to a free 45-minute Growth Session with a co-founder and leave with a plan for your team. |
| Язык | английский |
| Формат | один длинный лендинг с якорями + 4 отдельные страницы-брифа |
| Логотип | горизонтальный, тёмный вариант (`assets/Horizontal_Dark.svg`), монограмма (отдельный скрипт `monogram.js`), фавикон |
| Подпись в подвале | © 2026 North Whale Media. Part of North Whale Holdings |

## Палитра (из CSS)

| Роль | Цвет | Где |
|---|---|---|
| Чёрный фон | `#000`, `#080808`, `#050505`, `#090909` | шапка, тёмные секции, `theme-color` |
| Белый / «бумага» | `#fff`, `#f8f8f5` (`--sheet`) | светлые секции (класс `paper`) |
| Текст на светлом | `#101010` (`--print`), `#090909` | |
| Акцент (сигнальный жёлтый) | `#ffd400` (`--signal`) | основные кнопки «Get a free Growth Session», детали |
| Серые линии и вторичный текст | `#313131`, `#333`, `#444`, `#555`, `#ccc`, `#ddd`, `#e3e3e3` | разделители, подписи |

Итог: почти монохромная чёрно-белая гамма с одним жёлтым акцентом; кнопки жёлтые с чёрным текстом.

## Шрифты

| Шрифт | Роль |
|---|---|
| Bebas Neue (Regular) | заголовки H2, крупный капс |
| Space Grotesk (Regular, Bold) | основной текст, кнопки, H1 |
| DM Mono (Regular) | моноширинные подписи |

## Изображения

`Studio`, `Towers`, `Priority`, `Action`, `Roundtable` (шесть человек за круглым столом сверху), `Processor` (монограмма NWM на серебряном процессоре), `Leads`, `Summit` (заснеженная вершина с жёлтой орбитой). Анимации: canvas-фон в первом экране, вращающийся глобус в подвале, кнопка «Motion on» для отключения движения.

## Тон

Спокойный, деловой, на «you»: короткие фразы, без обещаний цифр результата. Ключевые формулы: «We help you grow your revenue», «Bring a challenge. Leave with a plan.», «Six specialists. One growth goal.», «Built in-house. Refined daily.», «No obligation to hire us.» Цены не показаны нигде.

## Структура страницы

| # | Блок (якорь) | Что там |
|---|---|---|
| 1 | Шапка и меню | How we help · Process · Team · AI system · FAQ · YouTube · Blog · Markets & resources · кнопка Free Growth Session |
| 2 | Первый экран | «Growth partner for $1M+ businesses. We help you grow your revenue.» Подзаголовок: работаем с командой над бизнес-моделью, оффером и воронкой продаж, чтобы рост превращался в прибыль. Кнопки: Get a free Growth Session; Watch intro 0:36. Подписи «45 min with a co-founder», «Your one-page plan» |
| 3 | Логотипы | «Our team has worked with»: Mercedes-Benz, Waldorf Astoria, Field Motion, Maserati, King’s Casino, INFINITI |
| 4 | `#intro` | Видео-обращение основателей (0:36); плашка Forbes 30 Under 30 «Our CEO, Màks Charyev», Blockchain Visionaries 2025 (ссылка на статью Forbes на испанском); приглашение на сессию |
| 5 | `#about` How we help | «How we help you scale». Что отслеживаем: Cost per new customer, Lead-to-sale conversion, Revenue per customer. Три направления: Demand (Attract the right buyers), Sales (Turn more leads into sales), Value (Earn more per customer) |
| 6 | `#plan` What you’ll leave with | Итоги сессии: A clear priority, A one-page action plan, A framework you can reuse. Интерактивная «книжка» Growth plan / Founder edition на 2 разворота: выбор приоритета (Impact, Effort, Evidence → First move) и план теста (One change, One owner, One measure) |
| 7 | `#approach` How we work | Четыре вкладки: Growth Session (Free · 45 minutes) → Strategy sprint (Paid consulting; результат — Your 90-day plan: финмодель, обновлённый оффер, список тестов воронки) → System build (3 or 6 months; работающая воронка с автоматическим follow-up и дашборд факт vs финмодель) → Retainer (Monthly partnership; еженедельный разбор продаж и маржи, ежемесячный отчёт о прибыли и план расходов) |
| 8 | `#team` | «Six specialists. One growth goal.» CEO (Growth strategy), COO (Delivery and operations), Product lead (Business model and economics), Art director (Brand and packaging), CTO (Sales data and automation), Growth marketer (Acquisition and retention) |
| 9 | `#agents` AI system | «Our proprietary AI system. Built in-house. Refined daily.» Три вкладки: Analyse (где теряем продажи), Build (как запускаемся быстрее), Optimise (стоит ли масштабировать); в каждой — что делает система и кто из сеньоров проверяет |
| 10 | `#faq` | 7 вопросов: что получу; что если не знаю проблему; подходит ли мой бизнес ($1M+ выручки, типичный партнёр $1M–$20M и маркетинг от $10 000 в месяц; также funded software-компании до первой продажи); что бесплатно и когда платить; работа с внутренней командой; кто проверяет работу AI; как понять, что окупается; какие рынки (UAE, Saudi Arabia, Oman, Qatar, Canada, Australia) |
| 11 | `#youtube` | «Where the money goes.» Один пример-видео (Illustrative example) + ссылка на бриф; ссылки на Instagram, TikTok, X, LinkedIn, YouTube |
| 12 | `#blog` Growth briefs | Фильтры All / Market entry / Sales / AI; карточки брифов |
| 13 | Финальный призыв | «Bring a challenge. Leave with a plan.» Кнопка на сессию |
| 14 | Подвал | Our markets с местным временем: Dubai, Riyadh, Muscat, Doha, Toronto, Sydney (глобус); навигация; Resources: MENA checklist, 30-enquiry audit (CSV), брифы; Watch: Founders’ note, Lead conversion, Market entry, Scaling ad spend; соцсети |

## Отдельные страницы-брифы

| Адрес | Заголовок |
|---|---|
| `/brief-unanswered-leads` | 100 leads. Where did the other 88 go? |
| `/brief-first-market` | UAE or Saudi Arabia? Design a fair first test. |
| `/brief-viewings` | Dubai property enquiries that never reach a viewing |
| `/brief-ai-review` | How we check an AI-generated growth report |

## Материалы для скачивания

- **30-enquiry audit** — CSV-шаблон на 30 заявок: Enquiry ID, Date, Source, Market, First question, Valid enquiry, Minutes to first reply, Question answered, Call booked, Call attended, Sale, Gross profit USD, Reason lost, Next action, Owner.
- **MENA checklist** — текстовый чек-лист, генерируется на странице.

## Форма записи на Growth-сессию (панель `#session`)

Поля: о чём хотите поговорить, что продаёте и кто покупает, краткое описание бизнеса, рынки (выбор одного или нескольких), что пробовали. Есть печатный рабочий лист «Free Growth Session — 45 minutes with a co-founder» с планом действий (приоритет, первый шаг, владелец и сроки, что измеряем, дата разбора).

## Что готово и что набросок

| Готово (работает на странице) | Набросок / не подключено |
|---|---|
| Вёрстка всех блоков, адаптив, анимации, отключение движения | **Запись на сессию не подключена**: форма показывает «Preview only… Booking isn’t connected yet», ничего не отправляет |
| Тексты блоков, FAQ, 4 брифа | Ссылки на соцсети ведут на внутренние окна сайта (`#social/...`), а не на реальные профили |
| Интерактивная книжка Growth plan, рабочий лист сессии | Видео: обращение основателей и 4 ролика в подвале — плейсхолдеры (подпись «Illustrative example») |
| Скачивание 30-enquiry audit (CSV) и MENA checklist | Нет квиза из 6 вопросов, календаря, CRM, страницы благодарности с видео CEO (их требует документ, §6) |
| | Нет лид-магнитов из первой волны документа (§10) и раздела кейсов «было → сделали → стало» |
