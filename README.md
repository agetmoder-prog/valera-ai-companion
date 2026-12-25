<div align="center">
  <img src="assets/banner.svg" alt="Valera AI Companion — Minecraft Java 26.3, Fabric, closed development" width="100%" />
</div>

# Valera AI Companion

**Developer / Розробник / Разработчик: serqn**

<div align="center">

**An intelligent Minecraft teammate · Розумний напарник у Minecraft · Умный напарник в Minecraft**

[English](#english) · [Українська](#українська) · [Русский](#русский)

[Latest update](#latest-update--останнє-оновлення--последнее-обновление) · [Development history](#development-log)

</div>

| 🎮 Platform | 🧩 Mod loader | 🔷 Development stage |
| :---: | :---: | :---: |
| Minecraft Java 26.3 | Fabric | Closed testing · R29–R32 test milestones |

> [!NOTE]
> **Public development journal only.** The mod, source code and downloads are not available yet.
> **Лише публічний журнал розробки.** Мод і вихідний код поки недоступні.
> **Только публичный журнал разработки.** Мод и исходный код пока недоступны.

## ✨ Project at a glance / Про проєкт / О проекте

| 6,454 | 4,222 | 20/20 |
| :---: | :---: | :---: |
| Catalogued items & blocks | Loaded recipes | Health at the verified mining milestone |

| Capability / Можливість / Возможность | Test status / Статус |
| --- | --- |
| ⛏️ Mining, crafting & return / Шахта, крафт і повернення / Шахта, крафт и возвращение | ✅ Diamond pickaxe verified in an isolated Peaceful test |
| 🛏️ Survival & bed / Виживання і сон / Выживание и сон | ✅ Bed, sleep, furnace and torches verified in-game |
| 📚 Item knowledge / Каталог предметів / Каталог предметов | ✅ Runtime registry and live lookups verified |
| 🌱 Farming / Фермерство / Фермерство | 🔶 39 fixture mechanics verified; worker integration tests continue |
| 🧭 F9 task chains / Ланцюжки задач / Цепочки задач | ✅ Signed queue verified; R32 GUI tested with historical replay |
| 🛡️ Multiplayer autonomy / Автономність на сервері / Автономность на сервере | 🛠️ Not yet fully verified |

**Development philosophy:** ordinary in-game actions, verifiable inventory and world receipts, configurable permissions, and transparent reporting of partial results. The aim is a companion that works with the player, not a replacement for the player.

---

## Latest update / Останнє оновлення / Последнее обновление

**R29–R32 · 25 Dec 2026 — Farm Intelligence & Smart F9**

- **English:** R29–R30 verified signed multi-step execution, pause/resume/STOP, exact transfers into registered double chests, and ordinary smelting of five earned iron ingots. The local Ukrainian/Russian lexicon contains 115,992 alias associations across 6,454 registry entries. R31 validated 39 distinct crop-handling mechanisms in isolated in-game fixtures; all 39 have candidate adapters, while combined worker validation continues. Greenhouse tests confirmed entrance/exit, mature-only harvesting, exact replanting, seed borrowing and protection of glass, fences, irrigation and all 19 cane bases. One live cycle yielded 6 cabbages, 32 peppers, 11 tomatoes and 2 wheat; health remained 20/20. Wet or inaccessible drops are not falsely credited. R32 introduces a Russian glass-style F9 dashboard with Inter, original icons, action-specific search, a visual task chain, permissions, diagnostics, farm reports and a deficit calculator. R32C passed 412 software checks. The calculator and optimizer rendered in actual Minecraft using authenticated historical inventory/report replay; the optimizer proposed crafting torches before depositing them, reducing a known deficit from 1 to 0 without adding actions. Live-current planner/worker integration and production multiplayer deployment remain under test. No downloads or source code are released.
- **Українська:** R29–R30 наживо підтвердили підписані багатокрокові задачі, паузу/продовження/STOP, точне складання предметів у зареєстровану подвійну скриню та звичайну переплавку п’яти добутих залізних злитків. Українсько-російський словник містить 115 992 зв’язки варіантів назв для 6 454 реєстрових записів. На ізольованому полігоні R31 перевірено 39 різних механік збору рослин; для всіх є адаптери-кандидати, комплексна перевірка виконавця триває. У теплиці підтверджено вхід/вихід, збір стиглих культур, точну пересадку, позичання насіння й захист скла, огорожі, зрошення та всіх 19 основ тростини. Один живий цикл дав 6 капустин, 32 перці, 11 помідорів і 2 пшениці при здоров’ї 20/20. Недоступні або мокрі предмети не зараховуються без підбору. R32 має російськомовний скляний F9 з Inter, власними іконками, пошуком за діями, візуальним ланцюжком, дозволами, діагностикою, звітом ферми й калькулятором дефіциту. R32C пройшов 412 програмних перевірок. Калькулятор і оптимізатор відображалися в реальному Minecraft за підписаними архівними даними; крафт факелів перед складанням зменшив відомий дефіцит із 1 до 0 без додавання дій. Жива інтеграція планувальника з поточним інвентарем і мережеве розгортання ще тестуються. Код і мод не публікуються.
- **Русский:** R29–R30 подтвердили в игре подписанные многошаговые задачи, паузу/продолжение/STOP, точное размещение предметов в зарегистрированном двойном сундуке и обычную переплавку пяти добытых железных слитков. Русско-украинский словарь содержит 115 992 связи вариантов названий для 6 454 реестровых записей. В изолированном игровом полигоне R31 проверены 39 различных механик сбора растений; для всех есть адаптеры-кандидаты, комплексные испытания исполнителя продолжаются. В теплице подтверждены вход/выход, сбор зрелых культур, точная пересадка, заимствование семян и защита стекла, ограждений, полива и всех 19 оснований тростника. Один живой цикл дал 6 капуст, 32 перца, 11 помидоров и 2 пшеницы при здоровье 20/20. Недоступные и мокрые предметы не засчитываются без подбора. R32 представляет русскоязычную стеклянную панель F9 с Inter, собственными иконками, поиском по действиям, визуальной цепочкой, разрешениями, диагностикой, отчётами фермы и калькулятором дефицита. R32C прошёл 412 программных проверок. Калькулятор и оптимизатор отображались в реальном Minecraft с подписанными архивными данными; крафт факелов перед передачей в сундук снизил известный дефицит с 1 до 0 без добавления действий. Живая интеграция планировщика с текущим инвентарём и сетевое развёртывание пока тестируются. Код и мод не публикуются.

---

### Previous milestone / Попередня віха / Предыдущий этап

**R27–R28 · 25 Dec 2026 — mining milestone & item knowledge**

- **English:** In an isolated Minecraft survival test on Peaceful, with the optional scoped ore scanner enabled, Valera crafted a stone pickaxe, mined and smelted iron, crafted an iron pickaxe, extended the mine safely, collected three diamonds, returned home and crafted a diamond pickaxe. The saved player inventory confirmed the finished pickaxe and full health/hunger (20/20); no item grants or admin gameplay commands were used. Bed placement, sleep, furnace fuel substitution, torch crafting and recovery of the return route were also verified. R28 now embeds the actual loaded registry: 3,726 items, 2,728 blocks and 4,222 recipes. All registry entries have categories; exact behavior of 45 Thaumcraft entries remains unconfirmed. Live catalog lookups and inventory classification passed. **In development:** F9 multi-step task preview/confirmation, durable task queue, targeted storage operations, searchable item selector with quantity control, and Ukrainian/Russian aliases (including common misspellings). Software tests are underway; unified live F9 execution and multiplayer deployment are not yet verified.
- **Українська:** В ізольованому тесті виживання Minecraft на мирній складності з увімкненим опційним сканером руд у межах шахти Валера скрафтив кам’яну кирку, добув і переплавив залізо, зробив залізну кирку, розширив шахту, зібрав три алмази, повернувся додому й скрафтив алмазну кирку. Збережений інвентар підтвердив кирку, здоров’я й ситість 20/20; предмети не видавалися, адміністративні ігрові команди не використовувалися. Також наживо перевірено встановлення ліжка, сон, альтернативне паливо печі, крафт факелів і відновлення зворотного маршруту. R28 містить фактичний реєстр: 3 726 предметів, 2 728 блоків і 4 222 рецепти. Усі записи мають категорії; точне призначення 45 записів Thaumcraft ще не підтверджено. Пошук у каталозі та класифікацію інвентаря перевірено наживо. **У розробці:** багатокрокові задачі F9 з попереднім переглядом і підтвердженням, стійка черга задач, точні операції зі скринями, пошук предметів із вибором кількості й українсько-російський словник варіантів назв. Є програмні перевірки; повний живий тест об’єднаного F9 та мережеве розгортання ще не підтверджено.
- **Русский:** В изолированном тесте выживания Minecraft на мирной сложности с включённым опциональным сканером руд в пределах шахты Валера изготовил каменную кирку, добыл и переплавил железо, сделал железную кирку, расширил шахту, собрал три алмаза, вернулся домой и скрафтил алмазную кирку. Сохранённый инвентарь подтвердил кирку, здоровье и сытость 20/20; выдача предметов и административные игровые команды не использовались. В живой игре также проверены установка кровати, сон, альтернативное топливо печи, изготовление факелов и восстановление пути обратно. R28 содержит фактический реестр: 3 726 предметов, 2 728 блоков и 4 222 рецепта. Все записи категоризированы; точное назначение 45 записей Thaumcraft пока не подтверждено. Поиск в каталоге и классификация инвентаря проверены в игре. **В разработке:** многошаговые задачи F9 с предварительным просмотром и подтверждением, устойчивая очередь задач, точные операции с сундуками, поиск предметов с выбором количества и словарь русских/украинских вариантов названий. Программные проверки идут; полный живой тест объединённого F9 и сетевое развёртывание ещё не подтверждены.

## Previous update / Попереднє оновлення / Предыдущее обновление

**R13–R14 integration tests · 24 Dec 2026**

- **English:** F9 neon UI, 14 individual permissions, and exact/equivalent/adaptive construction material modes. R14 passes protected coordinates to the navigation planner before movement. 165 module checks (14 new navigation checks) and 40 new conversational-phrase checks passed. Supported tasks accept ordinary Ukrainian and Russian phrases locally; arbitrary AI planning is not yet supported. A signed status exchange was verified in a private local world; full R14 route completion and GUI rendering remain under test.
- **Українська:** неонова тема F9, 14 окремих дозволів і три режими матеріалів будівництва. R14 враховує захищені координати під час планування маршруту. Пройдено 165 перевірок модуля (14 нових навігаційних) та 40 нових перевірок розмовних фраз. Підтримувані задачі приймаються звичайними українськими й російськими фразами локально; універсальне планування ШІ ще не реалізовано. Підписаний статус підтверджено в локальній тестовій копії; повний маршрут R14 та вигляд GUI ще перевіряються.
- **Русский:** неоновая тема F9, 14 отдельных разрешений и три режима строительных материалов. R14 учитывает защищённые координаты при поиске пути. Пройдены 165 проверок модуля (14 новых навигационных) и 40 новых проверок разговорных фраз. Поддерживаемые задачи принимаются обычными русскими и украинскими фразами локально; универсальное планирование ИИ пока не реализовано. Подписанный статус подтверждён в локальной тестовой копии, полное прохождение маршрута R14 и отображение GUI ещё проверяются.


> **Early development · Minecraft Java Edition 26.3 · Fabric**

[English](#english) · [Українська](#українська) · [Русский](#русский)

## English

**Valera AI Companion** is an experimental AI-powered Minecraft Java Edition 26.3 mod for Fabric. The aim is an autonomous companion that can explore, remember routes, gather resources, craft, build, farm, and recover from mistakes.

**Status:** active development, closed testing. This repository contains development notes only. No mod binaries, source code or public releases are available.

### Development log
- **0.9.34-test:** added scoped tracking of dropped sugar cane and safe dry pickup approaches; wet drops are excluded from movement targets. Twenty software test suites passed. In live multiplayer, after opening the greenhouse door, Valera completed 29 harvests, 19 replants and deposited 68 items with full health and no unverified crop actions. A separate live cane test confirmed that a water-bound drop was identified and skipped safely. Full cane-row collection, dry-drop pickup and automatic door handling are not yet validated.
- **0.9.33-test:** bounded row traversal preserves the lower cane stems and proceeds past individually inaccessible targets. Eighteen software suites passed. Live testing preserved all 19 bases, but pickup receipts failed and the chest count did not increase; work continued on drop tracking.
- **0.9.32-test:** multiplayer farm recovery preserves the active job and receipts across a bounded passive interruption rather than restarting it. Seventeen software suites passed; a live test confirmed one cane deposited after recovery, not a complete row.
- **0.9.31-test:** fixed multiplayer hotbar exhaustion by moving ordinary items into free inventory slots and waiting for server confirmation. Sixteen software test suites passed. A live survival server test confirmed a full hotbar was freed and farming continued to 28 harvests and 18 replants without unverified actions. Sugar cane routing, preservation of task progress and final chest delivery remain under investigation.
- **0.9.30-test:** experimental shortage-aware planting accounts for stocks, growing crops and seed reserves, falling back to the original crop when evidence is incomplete. Fifteen software test suites passed. In a private Minecraft world with the seasons mod enabled: four harvests, four replants, three verified crop substitutions, twelve items stored, return at full health and no unverified actions. Enabled only on the local test fixture; all-season and multiplayer compatibility are not yet validated.
- **0.9.29-test:** fixed persistent route storage on Windows, with isolated world identities. Thirteen software test suites passed. A private Minecraft world test confirmed that Valera saved a route, fully restarted the client, and revalidated all three historical steps while reaching the goal at full health. Multiplayer persistence and adaptive planting are not yet validated.
- **0.9.28-test:** bounded safe detour search after a failed short route, retaining the original goal. Twelve software test suites passed (including synthetic detours up to twelve steps). In a private Minecraft world: a known route and full farm cycle passed—six harvests, six replants, thirteen items stored, full health, no unverified actions. Persistent route memory is still being corrected.
- **0.9.27-test:** premature navigation cancellation addressed; a local farm cycle completed with one unverified action.
- **0.9.26-test:** prototype persistent route memory, food supply, task recovery and farm fixes; reduced unnecessary retries. Gameplay validation continues.
- **0.9.25-test:** navigation memory tested on a repeated in-game route; unreachable target handling identified for improvement.
- **0.9.24:** local harvest, replanting and chest storage verified; construction, mining, feeding and death recovery tested separately.

Compatibility with individual mods is being tested. No universal compatibility is claimed. Star or Watch this repository to follow the project.

---

## Українська

Valera — експериментальний мод-помічник для Minecraft Java Edition 26.3 на Fabric. Мета проєкту — навчити ігрового персонажа самостійно планувати завдання, орієнтуватися у світі, добувати ресурси, будувати та доглядати за фермою.

**Статус:** активна розробка та закриті випробування. Репозиторій містить лише журнал розробки. Мод, завантаження та вихідний код поки недоступні.

## Сумісність

Цільова платформа: Minecraft Java Edition 26.3, Fabric. Внутрішні випробування включають навігацію, рецепти та відновлення інвентарю з іншими модами; остаточний список сумісності ще не опубліковано.

## Напрями розвитку

- 🧭 Навігація та пам’ять перевірених маршрутів
- 🌱 Фермерство, збір і повторна посадка
- 🛠️ Видобуток ресурсів, крафт і будівництво
- 🍞 Виживання, самостійне забезпечення їжею та відновлення
- 🧠 Планування завдань і пошук альтернатив після невдач

## Журнал розробки

### 0.9.34-test · 23 грудня 2026

- Додано відстеження випавшої тростини та безпечні сухі підходи; предмети у воді не є ціллю руху. Пройдено 20 наборів програмних тестів.
- На сервері після відкриття дверей теплиці: 29 зборів, 19 пересадок, 68 предметів у скрині, повне здоров’я, без непідтверджених дій з культурами.
- Окремий живий тест підтвердив виявлення та безпечний пропуск дропа у воді. Повний збір ряду, підбір сухого дропа й автоматичне відкриття дверей ще не підтверджені.

### 0.9.33-test · 23 грудня 2026

- Обмежений обхід ряду з пропуском недоступних стебел і збереженням нижніх основ. Пройдено 18 наборів програмних тестів.
- У живій грі збережено всі 19 основ, але підбір врожаю не підтверджено й запас у скрині не збільшився.

### 0.9.32-test · 23 грудня 2026

- Збереження активної задачі й обліку після обмеженої пасивної паузи замість перезапуску ферми. Пройдено 17 наборів програмних тестів.
- На сервері після відновлення підтверджено здачу однієї тростини; повний ряд ще не пройдено.

### 0.9.31-test · 23 грудня 2026

- Виправлено заповнення хотбару в мережевій грі: звичайні предмети переміщуються у вільні слоти інвентарю з підтвердженням сервера.
- Пройдено 16 наборів програмних тестів. На реальному сервері виживання Валера звільнив хотбар і продовжив ферму: 28 зборів і 18 повторних посадок без непідтверджених дій.
- Маршрут до тростини, збереження прогресу й остаточна здача урожаю ще потребують виправлень.

### 0.9.30-test · 23 грудня 2026

- Експериментальний посів за дефіцитом враховує запаси, наявні посадки та резерв насіння; за неповних даних відновлює попередню культуру.
- Пройдено 15 наборів програмних тестів. У локальному Minecraft з увімкненим модом сезонів: 4 збори, 4 посадки, 3 підтверджені заміни культур, 12 предметів у скрині та повернення з повним здоров’ям, без непідтверджених дій.
- Режим доступний лише на тестовому полігоні; підтримку всіх сезонів і мережеву гру ще не підтверджено.

### 0.9.29-test · 23 грудня 2026
- Виправлено збереження перевірених маршрутів на Windows із розділенням пам’яті між світами.
- Пройдено 13 наборів програмних перевірок, включно з повторним запуском процесу, ізоляцією даних і відхиленням пошкоджених записів.
- **Підтверджено в одиночному Minecraft:** Валера записав маршрут, повністю перезапустив клієнт і повторно перевірив усі три збережені переходи на шляху до цілі. Здоров’я залишилося повним.
- Серверна пам’ять та адаптивний посів ще потребують окремих випробувань.

### 0.9.28-test · 23 грудня 2026
- Після відмови короткого маршруту Валера може шукати довший безпечний обхід, зберігаючи початкову ціль.
- Пройдено 12 наборів програмних тестів, включно із синтетичними обходами до 12 переходів.
- У локальному Minecraft підтверджено маршрут і повний фермерський цикл: 6 зібраних і 6 пересаджених рослин, 13 предметів у скрині, повернення з повним здоров’ям, без непідтверджених дій.
- Виправлення довготривалої пам’яті маршрутів ще в розробці.

### 0.9.27-test · 23 грудня 2026
- Виправлено помилку передчасного скасування руху після переходу на наступну клітинку.
- Додано регресійні перевірки підтвердження позиції, обмеженого очікування та небезпечних умов.
- Програмні перевірки пройдено; локальний фермерський цикл завершився з однією непідтвердженою дією.

### 0.9.26-test · 23 грудня 2026
- Додано прототип постійної пам’яті маршрутів і повторної перевірки збережених переходів.
- Підготовлено ланцюжки пошуку їжі, відновлення будівельного завдання й обслуговування ферми.
- Усунуто зайві повтори при недосяжній цілі. Повна автономність ще перевіряється.

### 0.9.25-test · 23 грудня 2026
- Підключено навігацію з пам’яттю попередніх переходів.
- У локальній грі підтверджено повторний прохід до відомої точки.
- Виявлено помилку надмірного пошуку на недосяжному маршруті.

### 0.9.24 · 23 грудня 2026
- Перевірено збір урожаю, повторну посадку та складання надлишку в сундук.
- Продовжено випробування будівництва, видобутку, їжі та відновлення після смерті.

## Як стежити за проєктом

Натисніть **Star** або **Watch**, щоб стежити за оновленнями. Публічні релізи не анонсовані: спочатку стабільність і реальні випробування, потім доступ до мода.

---

## Русский

**Valera AI Companion** — экспериментальный мод-помощник для Minecraft Java Edition 26.3 (Fabric). Цель — автономный игровой персонаж, способный исследовать мир, запоминать маршруты, добывать ресурсы, крафтить, строить, вести ферму и восстанавливаться после ошибок.

**Статус:** активная разработка, закрытые испытания. Этот репозиторий содержит только журнал разработки; скачивание мода и исходный код пока недоступны.

### Журнал изменений
- **0.9.34-test:** отслеживание выпавшего тростника и безопасных сухих подходов, предметы в воде исключены из целей движения. Пройдены 20 наборов программных тестов. На сервере после открытия двери теплицы: 29 сборов, 19 пересадок, 68 предметов в сундуке, полное здоровье, без неподтверждённых действий с культурами. Отдельный живой тест подтвердил безопасный пропуск дропа в воде. Полный ряд, подбор сухого дропа и автоматическое открытие дверей пока не подтверждены.
- **0.9.33-test:** ограниченный обход ряда с пропуском недоступных стеблей, сохранение нижних оснований. Пройдены 18 наборов программных тестов. В живой игре сохранены все 19 оснований, но подбор не подтверждён и запас в сундуке не вырос.
- **0.9.32-test:** сохранение задачи и учёта при ограниченной пассивной паузе вместо перезапуска фермы. Пройдены 17 наборов программных тестов; на сервере подтверждена сдача одного тростника после восстановления, но не полного ряда.
- **0.9.31-test:** исправлено переполнение хотбара в сетевой игре: обычные предметы перемещаются в свободные слоты инвентаря с подтверждением сервера. Пройдены 16 наборов программных тестов. На реальном сервере выживания Валера освободил хотбар и продолжил ферму: 28 сборов и 18 пересадок без неподтверждённых действий. Маршрут к тростнику, сохранение прогресса и окончательная сдача урожая ещё требуют исправлений.
- **0.9.30-test:** экспериментальный посев по дефициту учитывает запасы, растущие культуры и резерв семян; при неполных данных восстанавливает прежнюю культуру. Пройдены 15 наборов программных тестов. В одиночной игре с включённым модом сезонов: 4 сбора, 4 посадки, 3 подтверждённые замены культур, 12 предметов в сундуке, возвращение с полным здоровьем без неподтверждённых действий. Режим включён лишь на локальном полигоне; все сезоны и сетевой режим ещё не проверены.
- **0.9.29-test:** исправлено постоянное хранение маршрутов на Windows с разделением памяти миров. Пройдены 13 наборов программных тестов. В одиночном Minecraft Валера сохранил маршрут, полностью перезапустил клиент и повторно проверил все три сохранённых перехода, достигнув цели с полным здоровьем. Серверная память и адаптивный посев ещё требуют испытаний.
- **0.9.28-test:** ограниченный поиск более длинного безопасного обхода после отказа короткого маршрута, с сохранением цели. Пройдены 12 наборов программных тестов (включая синтетические обходы до 12 шагов). В локальной игре подтверждены маршрут и полный цикл фермы: 6 сборов, 6 пересадок, 13 предметов в сундуке, возвращение с полным здоровьем, без неподтверждённых действий. Исправление постоянной памяти маршрутов продолжается.
- **0.9.27-test:** преждевременное прерывание навигации исправлено; локальный цикл фермы завершён с одной неподтверждённой операцией.
- **0.9.26-test:** прототип постоянной памяти маршрутов, снабжение едой, восстановление задач и исправления фермы; сокращены лишние повторные попытки.
- **0.9.25-test:** проверен повторный проход по знакомому маршруту; обнаружена проблема недостижимых целей.
- **0.9.24:** локально подтверждены сбор урожая, пересадка и сдача в сундук; отдельно проверялись стройка, добыча, питание и возрождение.

Совместимость с другими модами проверяется. Следите за развитием через Star или Watch.
