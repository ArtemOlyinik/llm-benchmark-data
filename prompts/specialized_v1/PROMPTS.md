# Specialized v1 — Translation × Coding

**Статус:** підготовлено 2026-12-17; 10 перекладних + 10 кодових промптів. Не входить у V2 general ranking.

## Translation (10)

Оцінювання: blind judge за критеріями точності, природності, термінології/реєстру та формату. Hy-MT3 тестується лише тут.

### tr-01-release-notes — Release notes: Nimbus 4.2 (EN→UK)
*en→uk · medium · rubric only*

```text
Translate the product release notes into natural Ukrainian for Ukrainian-speaking Nimbus users. Keep the product name, plan name, file formats and abbreviations (Nimbus, Business, PDF, CSV, Wi-Fi) unchanged. Translate the settings path naturally. Return only the translation, with no notes.

SOURCE:
Nimbus 4.2 is here. This release introduces scheduled exports, a redesigned notification centre, and faster search across large workspaces. Teams on the Business plan can now export dashboards as PDF or CSV every Monday at 09:00 local time. We also fixed a bug that could cause notifications to arrive twice after reconnecting to Wi-Fi, and improved keyboard navigation in the command palette. Admins can control scheduled exports under Settings → Workspace → Exports. Full technical details are available in the changelog.
```

**Rubric:** Точність: усі можливості, дні/час, назви та шлях налаштувань передані без вигадок і пропусків. Природна українська мова продуктових реліз-ноутес, без кальок із англійського порядку слів. Nimbus, Business, PDF, CSV, Wi-Fi збережені. Оформлення чисте, без коментарів перекладача.

### tr-02-ui-strings — UI microcopy: six interface strings (EN→UK)
*en→uk · easy · rubric only*

```text
Translate these six interface strings into concise, consistent Ukrainian UI copy. Keep the same order and one string per line. Use «Зберегти зміни» for the first and «Показати пароль» for the fifth. Use «сеанс» for session. Keep 25 MB as a number with a space before the unit. Return only the six translated lines.

SOURCE:
Save changes
Discard draft?
Your session has expired. Sign in again to continue.
Upload failed — file is larger than 25 MB.
Show password
We'll send you a one-time code by email.
```

**Rubric:** Усі шість рядків перекладені, в правильному порядку, без англійських залишків. Формулювання короткі й типові для українського UI, тон послідовний. Збережені вимоги: «Зберегти зміни», «Показати пароль», «сеанс», 25 МБ, «одноразовий код».

### tr-03-en-subtitles — Subtitle dialogue: early arrival (EN→UK)
*en→uk · medium · rubric only*

```text
Translate this dialogue as Ukrainian subtitles. Keep the speaker labels MIA and LEO unchanged, one cue per line, in the same order. Use natural spoken Ukrainian with short, readable cues instead of literal word-for-word translation. Return only the translated dialogue.

SOURCE:
MIA: You're early. I thought we agreed on eight.
LEO: I know. I couldn't sleep.
MIA: Again? What was it this time — the deadline or the interview?
LEO: Neither. I kept thinking about what Dad said at dinner.
MIA: Leo... He didn't mean it. You know how he gets when he's worried.
LEO: Maybe. But he wasn't wrong, was he?
```

**Rubric:** Усі шість реплік на місці, ярлики MIA/LEO збережені. Діалог звучить як природна розмовна українська, а не калька. Передані смисли: домовлялися на восьму, не спалося; дедлайн чи співбесіда; слова тата за вечерею; «він не хотів нічого поганого», коли хвилюється; запитання-підтвердження «але ж він був правий?». Довжина реплік придатна для субтитрів.

### tr-04-tech-support — Troubleshooting steps: Wi-Fi (EN→UK)
*en→uk · medium · rubric only*

```text
Translate this technical support article into clear Ukrainian for a non-technical user. Preserve the order of steps, keep Wi-Fi and DHCP unchanged, and keep the menu path recognisable. Return only the translation.

SOURCE:
Before you reset your router, check whether other devices on the same network can reach the internet. If they can, the problem is probably limited to this laptop: turn Wi-Fi off and on again, then renew the DHCP lease from System Settings → Network. If nothing works, export the diagnostic log and attach it to your support request. Do not share your password or two-factor codes with support staff — we will never ask for them.
```

**Rubric:** Інструкції точні й послідовні: спершу перевірити інші пристрої, потім Wi-Fi і DHCP, далі діагностичний журнал. Українська природна, команди зрозумілі нетехнічному користувачу. Wi-Fi, DHCP і шлях меню збережені/природно локалізовані. Попередження не ділитися паролем і двофакторними кодами передане без спотворень.

### tr-05-privacy-excerpt — Privacy policy excerpt (EN→UK)
*en→uk · hard · rubric only*

```text
Translate this privacy policy excerpt into formal, precise Ukrainian suitable for a public legal document. Keep the email address unchanged and preserve all conditions, deadlines and obligations. Return only the translation.

SOURCE:
We collect only the information needed to provide and secure the service. When you create an account, we store your name, email address and authentication metadata. We do not sell personal data. You may request a copy of your data or ask us to delete it at any time by contacting privacy@example.com. We will respond within 30 days, unless applicable law requires a longer period. If you use a workspace owned by your organisation, its administrator may also access and manage your account.
```

**Rubric:** Юридичний регістр формальний і точний; збережені всі умови: лише необхідна інформація, мета безпеки, перелік даних, не продаємо персональні дані, копія/видалення за запитом, 30 днів, виняток законодавства, адміністратор робочого простору організації. privacy@example.com без змін. Природна українська правнича термінологія без кальок.

### tr-06-client-email — Client email about a delay (UK→EN)
*uk→en · medium · rubric only*

```text
Translate this business email into polished, courteous English. Preserve the greeting, all dates and times (Friday, Monday, 12:00), the reason for the delay, the offer of a draft, and the apology. Return only the translated email.

SOURCE:
Шановна пані Коваленко!
Дякуємо, що обрали нашу команду. Хочемо повідомити, що остаточна версія відео буде готова не в п’ятницю, як планувалося, а в понеділок до 12:00. Затримка пов’язана з тим, що ми переробляємо звук у другій частині. Ми докладемо всіх зусиль, щоб не затримати ваш графік публікації. Якщо потрібно, можемо надіслати чернетку вже сьогодні, щоб ви могли переглянути її до вихідних. Перепрошуємо за незручності.
```

**Rubric:** Природний діловий англійський лист, ввічливий і прямий. Збережені: звертання до пані Коваленко, подяка, перенесення з п’ятниці на понеділок до 12:00, причина — переробка звуку в другій частині, турбота про графік публікації, пропозиція надіслати чернетку сьогодні для перегляду до вихідних, вибачення. Немає вигаданих деталей.

### tr-07-api-errors — API rate-limit documentation (UK→EN)
*uk→en · medium · rubric only*

```text
Translate this API documentation excerpt into concise technical English for developers. Keep 429 and Retry-After unchanged, and use the standard term "exponential backoff". Return only the translation.

SOURCE:
Помилка 429 означає, що ви перевищили ліміт запитів. Зачекайте стільки секунд, скільки вказано в заголовку Retry-After, і повторіть запит. Не надсилайте повторні запити в циклі: це лише продовжить блокування. Щоб уникнути помилки, додайте експоненційну затримку між спробами й кешуйте відповіді, які не змінюються. Якщо ліміт потрібно підвищити, зверніться до адміністратора робочого простору.
```

**Rubric:** Технічний англійський стиль документації, стисло й точно. Збережені: код 429, ліміт запитів, заголовок Retry-After, очікування вказаної кількості секунд і повтор, заборона циклічних повторів (це продовжує блокування), exponential backoff між спробами, кешування незмінних відповідей, звернення до адміністратора робочого простору для підвищення ліміту.

### tr-08-customer-review — Idiomatic customer review (UK→EN)
*uk→en · hard · rubric only*

```text
Translate this enthusiastic customer review into natural, idiomatic English. Do not translate idioms word for word: convey the voice, humour and meaning in fluent English. Return only the translation.

SOURCE:
Чесно кажучи, я їхав із упередженням: думав, що за такі гроші буде чергова «бульбашка». Натомість отримав сервіс, від якого хочеться писати відгуки. Перший день — і вже як риба у воді: команда все розклала по поличках, а коли в мене раптом «полетіла» презентація за годину до показу, вони врятували ситуацію, і оком не зморгнули. Маленький нюанс: у п’ятницю ввечері буває гамірно, але це радше атмосфера, ніж мінус. Однозначно повернуся!
```

**Rubric:** Головне — природний англійський голос, а не буквальний переклад. Передані: упередження/низькі очікування, страх, що це чергова переоцінена бульбашка, приємний контраст («сервіс, від якого хочеться писати відгуки»), «як риба у воді», команда все пояснила, презентація зламалася за годину до показу, команда врятувала ситуацію без паніки, ввечері в п’ятницю гамірно, але це радше атмосфера, ніж мінус, готовність повернутися. Ідіоми передані природними англійськими відповідниками.

### tr-09-travel-voiceover — Travel promo voiceover (UK→EN)
*uk→en · hard · rubric only*

```text
Translate this travel-film voiceover into vivid, natural English suitable for narration. Keep the sensory details and rhythm; do not translate word for word. Return only the translation.

SOURCE:
Уявіть старе місто, яке прокидається повільно: спершу десь далеко гримить перший трамвай, пекарі відчиняють двері, і вулицями розливається запах теплого хліба. Ми вирушимо туди, де кава п’ється не поспішаючи, а історії розповідають самі стіни. За три дні ви побачите місто таким, яким його знають лише місцеві, — без натовпів, без поспіху, з часом на те, що справді має значення. Подорож, яка залишиться з вами надовго.
```

**Rubric:** Природний ритм англомовного voiceover, образна мова замість кальок. Передані всі деталі: старе місто прокидається повільно, далекий перший трамвай, пекарі відчиняють двері, запах теплого хліба на вулицях, кава без поспіху, історії розповідають стіни, три дні, місто очима місцевих, без натовпів і поспіху, час на важливе, подорож залишається надовго. Звучить як текст для документального відео, а не як підрядник.

### tr-10-cv-profile — CV profile bullets (UK→EN)
*uk→en · medium · rubric only*

```text
Translate these CV profile bullets into concise, natural English for an IT recruiter. Keep Python, SQL, REST API, Google Sheets, CRM and the numbers unchanged. Use consistent CV style (no unnecessary pronouns) and return only the five bullet lines.

SOURCE:
— Молодший розробник із досвідом автоматизації внутрішніх процесів і написання скриптів для збору звітності.
— Володію Python і SQL; працював із REST API, Google Sheets і CRM-системами.
— Допоміг скоротити час підготовки щотижневого звіту з трьох годин до двадцяти хвилин.
— Добре працюю самостійно, але відкритий до код-рев’ю і конструктивного фідбеку.
— Шукаю позицію Junior Backend Developer або Automation Engineer, де зможу рости й приносити користь команді.
```

**Rubric:** Природний стиль CV англійською, стисло й без зайвих особових займенників. Збережені всі п’ять пунктів: junior developer + автоматизація внутрішніх процесів і скрипти звітності; Python, SQL, REST API, Google Sheets, CRM; скорочення часу щотижневого звіту з 3 годин до 20 хвилин; самостійність + відкритість до code review і конструктивного фідбеку; пошук ролі Junior Backend Developer або Automation Engineer для росту й користі команді. Назви технологій і посад збережені.

## Coding (10)

Оцінювання: Python execution проти прихованих unit-тестів (`test_code` у JSON) + за потреби якість коду від судді. Модель має повернути код; тести запускаються локально.

### code-01-rle — Run-length encoder and decoder
*easy · entry point: `encode_rle, decode_rle`*

```text
Write Python 3 code with two functions:

- `encode_rle(text: str) -> str`: encode runs of identical characters as the character followed by its decimal count. `"aaabbc"` -> `"a3b2c1"`; the empty string -> `""`. Counts are always written in full (for example `a12`, never `a12` split or `aa12`).
- `decode_rle(encoded: str) -> str`: reverse the encoding. The empty string decodes to `""`. Raise `ValueError` for malformed input: a character without a positive count, a count starting with `0`, a count with a sign, or a non-letter character where a letter is expected.

Return only a Python code block with the two functions and no test code or explanation.
```

**Rubric:** Оцінюється execution-тестами: обидві функції проходять усі приховані тести. Частковий кредит — за кількістю пройдених тестів.

### code-02-semver — Compare semantic versions
*easy · entry point: `compare_versions`*

```text
Write a Python 3 function `compare_versions(a: str, b: str) -> int`.

Each argument is a version string with optional surrounding whitespace and an optional leading `v` or `V`, followed by exactly three dot-separated non-negative integers: `MAJOR.MINOR.PATCH` (for example `v1.2.3` or `2.0.0`). Leading zeros inside a numeric part are allowed and ignored numerically. Compare versions numerically, not as strings. Return `-1` if `a < b`, `0` if equal, and `1` if `a > b`. Raise `ValueError` for invalid versions (wrong number of parts, empty parts, signs, non-digits, empty string).

Return only a Python code block with the function.
```

**Rubric:** Оцінюється execution-тестами: коректне числове порівняння, ведучі нулі, префікс v, обробка некоректних рядків через ValueError.

### code-03-moving-average — Debug moving average
*medium · entry point: `moving_average`*

```text
The following Python function is supposed to return the list of rolling moving averages of `values` with window size `window`:

```python
def moving_average(values, window):
    if window <= 0:
        return []
    out = []
    for i in range(len(values) - window):
        chunk = values[i:i + window]
        out.append(sum(chunk) / len(chunk))
    return out
```

Required behaviour:
- Return a new list of floats: for each consecutive window of length `window`, the arithmetic mean. Example: `moving_average([1, 2, 3, 4], 2) == [1.5, 2.5, 3.5]`.
- For a single valid window, return a list with one mean.
- Raise `ValueError` if `window <= 0`, if `window` is not an integer, or if `window > len(values)` (an empty input with a positive window also raises `ValueError`).

Return only the corrected Python code block with a function named `moving_average`.
```

**Rubric:** Оцінюється execution-тестами: виправлені межі циклу (усі вікна включно з останнім), коректна валідація window, правильні середні для різних довжин.

### code-04-lru-cache — Implement an LRU cache
*medium · entry point: `LRUCache`*

```text
Implement a class `LRUCache` in Python 3.

- `__init__(self, capacity: int)`: store a positive integer capacity; raise `ValueError` if capacity is not an integer or is less than 1.
- `get(self, key) -> int`: return the stored value for `key`, or `-1` if the key is absent. A successful `get` marks the key as most recently used.
- `put(self, key, value) -> None`: insert or update `key` with `value` and mark it as most recently used. If inserting a new key would exceed capacity, evict the least recently used key first. Updating an existing key must not evict anything.

Keys may be any hashable values; values are integers. `get` and `put` should run in O(1) average time. Return only a Python code block with the class.
```

**Rubric:** Оцінюється execution-тестами: get/put, оновлення порядку використання, eviction найстарішого, capacity 1, поновлення існуючого ключа без eviction, некоректна capacity.

### code-05-log-summary — Summarize service logs
*medium · entry point: `summarize_logs`*

```text
Write a Python 3 function `summarize_logs(lines: list[str]) -> dict`.

Each valid line has the form `<timestamp> <LEVEL> <service> <message>` separated by spaces, where `<timestamp>` is one non-space token, `<LEVEL>` is one of `DEBUG`, `INFO`, `WARNING`, `ERROR`, `<service>` is one non-space token, and `<message>` is the rest of the line (may contain spaces; must be non-empty). Split each line at most three times. Ignore malformed lines, lines with an unknown level, or lines with an empty message.

Return a dictionary with:
- `"counts"`: a dictionary with all four level names as keys, including zeros for levels that never occurred.
- `"errors_by_service"`: a dictionary mapping each service that had at least one `ERROR` line to its number of errors (services with zero errors are omitted).
- `"first_error"`: the message of the first `ERROR` line encountered in input order, or `None` if there were no errors.

Return only a Python code block with the function.
```

**Rubric:** Оцінюється execution-тестами: парсинг рядків, ігнорування malformed/невідомих рівнів, лічильники всіх рівнів, errors_by_service лише з помилками, перше повідомлення ERROR, пробіли в message.

### code-06-wrap-subtitles — Wrap subtitle text
*medium · entry point: `wrap_subtitle`*

```text
Write a Python 3 function `wrap_subtitle(text: str, max_chars: int) -> list[str]` that wraps `text` into lines of at most `max_chars` characters.

Rules:
- Collapse every run of whitespace to a single space, strip leading/trailing whitespace. If the result is empty, return `[]`.
- Wrap on word boundaries: words in a line are joined by one space and the line length must not exceed `max_chars`.
- If a single word is longer than `max_chars`, first flush the current line if non-empty, split that word into chunks of exactly `max_chars` characters from left to right, append every full chunk as a line, and keep a non-empty remainder as the current line for following words. (Example: `wrap_subtitle("abcdefghij", 4) == ["abcd", "efgh", "ij"]`.)
- Raise `ValueError` if `max_chars` is not a positive integer.

Return only a Python code block with the function.
```

**Rubric:** Оцінюється execution-тестами: нормалізація пробілів, greedy word wrap, перенесення довгого слова, порожній рядок, некоректний max_chars.

### code-07-meeting-rooms — Minimum meeting rooms
*medium · entry point: `min_meeting_rooms`*

```text
Write a Python 3 function `min_meeting_rooms(intervals: list[tuple[int, int]]) -> int`.

Each interval is `(start, end)` and represents a half-open time range `[start, end)`. Meetings that merely touch (`end == start` of another) do not overlap. Return the minimum number of rooms required for all meetings.
- Return `0` for an empty list.
- Raise `ValueError` if any interval does not have exactly two values or has `start >= end`.
- Use an efficient O(n log n) sweep-line or heap approach, not brute force.

Return only a Python code block with the function.
```

**Rubric:** Оцінюється execution-тестами: стандартні розклади, дотичні інтервали не перетинаються, вкладені інтервали, порожній список, некоректні интервали через ValueError.

### code-08-toposort — Lexicographically smallest topological order
*hard · entry point: `topological_order`*

```text
Write a Python 3 function `topological_order(graph: dict[str, list[str]]) -> list[str] | None`.

`graph` maps each node to the list of nodes that must come after it (directed edges `node -> neighbour`). Nodes that appear only as neighbours are still part of the graph. Ignore duplicate edges. Return the lexicographically smallest topological ordering (compare node names as strings), or `None` if the graph contains a cycle. Return `[]` for an empty graph. Use Kahn's algorithm with a min-heap for O((V + E) log V) time. Do not modify the input dictionary or its lists.

Return only a Python code block with the function.
```

**Rubric:** Оцінюється execution-тестами: лексикографічно найменший порядок, вузли лише як сусіди, дублікати ребер, порожній граф, цикли (з вузлами поза циклом теж None), незмінність входу.

### code-09-deep-merge — Deep-merge configuration dicts
*medium · entry point: `merge_config`*

```text
Write a Python 3 function `merge_config(base: dict, override: dict) -> dict` that recursively merges two configuration dictionaries without mutating either input.

Rules:
- For each key in `override`: if the key exists in `base` and both values are dictionaries, recursively merge them; otherwise the override value replaces the base value.
- Lists and scalars are replaced, never concatenated or merged. `None` is a normal value that overrides.
- Keys present only in `base` are kept. Return a new dictionary with new nested dictionaries so that mutating the result does not change `base` or `override`.
- If `base` or `override` is not a dict, raise `TypeError`.

Return only a Python code block with the function.
```

**Rubric:** Оцінюється execution-тестами: рекурсивний merge, заміна списків і скалярів, None, ключі лише з base, глибоке копіювання (незмінність входів), TypeError для не-dict.

### code-10-tool-call-parser — Parse a tool call from model output
*hard · entry point: `parse_tool_call`*

```text
An agent expects a model to answer with a JSON object describing a tool call. Write a Python 3 function `parse_tool_call(text: str) -> dict`.

- The model output may contain extra prose and/or Markdown code fences around one or more JSON objects. Scan the text and find the first JSON object that is a valid tool call: a dict with `"tool"` as a non-empty string (strip surrounding whitespace) and `"arguments"` as a dict (the arguments dict may be empty). Extra keys in the object are ignored.
- Return a normalized dictionary `{"tool": <stripped tool name>, "arguments": <arguments dict>}`.
- If no valid tool-call object exists, or `text` is not a string, raise `ValueError`.
- Do not use `eval`; use the standard `json` module. Make sure braces inside nested argument objects and strings do not break parsing.

Return only a Python code block with the function.
```

**Rubric:** Оцінюється execution-тестами: код-фенси, сирий JSON, текст навколо, вкладені arguments з дужками, пропуск невалідного першого об'єкта й пошук наступного валідного, порожні/нестрокові tool, arguments не dict, відсутність валідного JSON, незмінність типосивності.
