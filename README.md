# Primo-проект «PdfInvoiceToCsv» (v2)

Прочитать **все PDF-файлы** счетов из входной папки и сформировать **один общий CSV-файл**.

Вход: `G:\PdfInvoiceToCsv\input_data\Invoice # 6.pdf` … `Invoice # 24.pdf` (19 файлов).
Выход: `G:\PdfInvoiceToCsv\output\invoices.csv` (разделитель — **точка с запятой**, кодировка **utf-8**).

> **v2 — переработка по требованию: процесс построен ТОЛЬКО на встроенных активностях.**
> C#-скриптов (узлов `WFCSScript`) в проекте нет, подпроцесса `ParseInvoice.ltw` нет.
> Вся логика — в свойствах встроенных активностей: выражения `WFAssign`/`WFIf`
> (тернарники, `.Replace`, LINQ `OrderBy`) и регулярные выражения `WFStringRegex`.

## Состав проекта

```
PdfInvoiceToCsv\
├── project.ltp            — файл проекта (открывать в Studio именно его)
├── Main.ltw               — весь процесс: одна последовательность, ~35 узлов
├── input_data\            — входные PDF (уже заполнена)
├── output\                — сюда пишется invoices.csv (создаётся процессом сам)
├── README.md
└── _tools\                — сервисные скрипты разработки (не часть процесса):
    ├── gen_v2.py          — генератор Main.ltw v2 (воспроизведён из кода)
    ├── sim_parse_v2.py    — зеркало логики Main.ltw на Python + прогон по 19 счётам
    ├── tree_v2.py         — проверка дерева/TextTag/BOM/CRLF/GUID
    ├── all_invoices.txt   — полный текст всех 19 счетов (исходный материал проверки)
    ├── expected_invoices.csv — эталонный CSV (19 строк)
    └── donors\            — выгруженные эталонные блоки активностей (REF 1.0.6.1 + Learning)
```

## Как запустить

1. Primo Studio → **File → Open** → выбрать `G:\PdfInvoiceToCsv\project.ltp`.
2. Открыть `Main.ltw` → **Run** (или F5).
3. Аргументы (если запустить без значений, подставятся значения по умолчанию):

| Аргумент | Тип | По умолчанию | Назначение |
|---|---|---|---|
| `in_InputFolder` | System.String | `G:\PdfInvoiceToCsv\input_data` | папка с PDF-файлами |
| `in_OutputCsvFile` | System.String | `G:\PdfInvoiceToCsv\output\invoices.csv` | путь к итоговому CSV |

4. Результат: `output\invoices.csv` + записи в логе процесса.

## Формат CSV

Первая строка — заголовок, затем по строке на счёт, строки отсортированы по номеру счёта
(номер берётся из имени файла `Invoice # N.pdf`):

```
Компания;Владелец счета;Дата счета;Дата погашения;Номер счета;Сумма
УГМК;Андрей Козицын;1999;09/30/2021 09:28:55;29356;1399,00
ГК «» ТАИФ;Альберт Шигабутдинов;1995;09/30/2021 09:28:55;74136;2822,00
Металлоинвест;Максим Губиев;2004;09/30/2021 09:28:55;34484;704,00
…(всего 19 строк)…
Трансмашхолдинг;Петр Синьшов;2002;09/30/2021 09:28:55;10467;1626,00
```

- `Сумма` — как в PDF, но без пробелов-разрядов и знака `$`: `2 822,00 $` → `2822,00`.
- Даты — дословно из PDF (`1995`, `09/30/2021 09:28:55`).

## Как устроено (только встроенные активности)

`Main.ltw` — верхний уровень (14 узлов):

1. `WFAssign` — `InputFolder` ← `in_InputFolder`.
2. `WFAssign` — `OutputCsvFile` ← `in_OutputCsvFile`.
3. `WFAddToLog` — лог старта.
4. `WFAssign` — `OutputDir = System.IO.Path.GetDirectoryName(OutputCsvFile)`.
5. `WFCreateDirectory` — создать каталог вывода.
6. `WFSearchFile` — `*.pdf` во входной папке → `foundFiles` (`String[]`, тип как в REF).
7. `WFIf` `foundFiles == null || foundFiles.Length == 0` → `WFAddToLog`(ошибка) + `WFExitSequence`.
8. `WFAssign` — сортировка в `PdfFiles` (`List<String>`):
   `foundFiles.OrderBy(f => Regex.Match(f, @"#\s*(\d+)").Success ? Convert.ToInt32(…Groups[1].Value) : Int32.MaxValue).ToList<String>()`
   (выражение свойства встроенной активности, не скрипт; паттерн `OrderBy…ToList` — по REF).
9. `WFDataTableCreate` — таблица `dt_Invoices` (6 столбцов = заголовки CSV).
10. `WFForEach` по `PdfFiles` (итератор `PdfFile`, `DType=System.String`):
    - `WFAddToLog` — какой файл обрабатывается;
    - `WFTryCatch` (исключение → глобальная `ParseError`):
      - **Try** (18 узлов):
        1. `WFReadText` — PDF → текст `PdfText`;
        2. 12 × `WFStringRegex` (группа 1; `SearchStr` — «чистое» регулярное выражение,
           сохраняется дословно) — пары **вперёд/назад** для устойчивости к порядку строк
           и к фрагментации текста PDF:
           `CompanyFwd/Rev`, `OwnerFwd/Rev`, `DateFwd/Rev`, `DueFwd/Rev`, `PoFwd/Rev`, `TotalFwd/Rev`;
        3. 6 × `WFAssign` — итог каждого поля тернарником:
           `X = IsNullOrEmpty(XFwd) ? XRev : XFwd` (для `Total` + `.Replace(" ", "")`);
        4. `WFIf` — «не все поля найдены ИЛИ владелец не похож на имя» →
           **Then**: `WFAddToLog`(ошибка, все 6 значений) — файл пропущен;
           **Else**: `WFDataTableAddRow` (строка в `dt_Invoices` **по именам столбцов**,
           словарь `Dictionary<String,Object>` — способ из RU Learning «Таблицы») +
           `WFAddToLog`(успех, счётчик строк);
      - **Catch**: `WFAddToLog`(ошибка: файл + `ParseError.Message`) —
        **обработка продолжается с следующим файлом**.
11. `WFIf` `dt_Invoices.Rows.Count == 0` → `WFAddToLog`(ошибка) + `WFThrow` (CSV не создаётся).
12. `WFDataTableToCsv` — таблица → строка `CsvText` (разделитель `;`).
13. `WFWriteFile` — запись `invoices.csv` (utf-8).
14. `WFAddToLog` — итог (число строк, путь).

### Регулярные выражения (группа 1, «как есть» в свойстве `SearchStr`)

| Поле | Вперёд (визуальный порядок) | Назад (потоковый порядок) |
|---|---|---|
| Компания | `INVOICE\s*\r?\n\s*(…буквы…{2,})` | `(…буквы…{2,})\s*\r?\nINVOICE` |
| Владелец | `PO Number\s*:\s*\d{1,9}\r?\n(?!\s*Due Date)([^\r\n]+)\s*\r?\n\s*Due Date` | `Due Date(:(дата))?\s*\r?\n(?!\s*PO Number)([^\r\n]+)…PO Number` (допускает разорванную строку PO) |
| Дата счёта | `(?<!Due )Date\s*:\s*(\d{4})` | `(\d{4})\s*:\s*(\r?\n)?Date` |
| Дата погашения | `Due Date\s*:\s*(дд/мм/гггг [чч:мм:сс]?)` | `(дд/мм/гггг [чч:мм:сс]?)\s*:\s*(\r?\n)?Due Date` |
| Номер (PO) | `PO Number\s*:\s*(\d{1,9})` | `(\d{1,9})\s*:\s*(\r?\n)?PO Number` |
| Сумма | `(?<![A-Za-z])Total\s*:\s*(\d[\d\s]*,\d{2})` | `(\d[\d\s]*,\d{2})\s*\$?\s*:\s*(\r?\n)?Total` |

Пара вперёд/назад + `IsNullOrEmpty`-тернарник делает извлечение **независимым от порядка
строк** (визуальный top-to-bottom или потоковый) и от того, как `WFReadText` разложит
текст (строка «метка : значение» целиком либо метка/`:`/значение по отдельным строкам —
`\s*` проходит и через переносы). Совпадение `Subtotal`/`Balance Due` для суммы
исключено lookbehind `(?<![A-Za-z])`, совпадение `Date` внутри `Due Date` — lookbehind
`(?<!Due )`.

## Политика ошибок

| Ситуация | Поведение |
|---|---|
| PDF-файлов нет | лог-ошибка + `WFExitSequence` (процесс завершается без CSV) |
| файл не читается (исключение в Try) | лог-ошибка (файл + `ParseError.Message`), **остальные файлы обрабатываются** |
| файл прочитан, но поля не извлечены (WFIf Then) | лог-ошибка (файл + все 6 значений), файл пропущен, остальные обрабатываются |
| не удалось разобрать ни один счёт | лог-ошибка + `WFThrow` (CSV не создаётся) |

## Проектирование и проверка

- Формат `.ltw`/`project.ltp` — по `G:\PrimoLibrary\01-ltw-format.md`; методология —
  `04-design-patterns.md`; валидация — `05-validation.md`. Готовых решений задач не
  использовалось: процесс собран заново под эту задачу.
- Свойства узлов скопированы из **реальных** блоков: REF 1.0.6.1
  (`G:\PrimoFramework\frame\reframework\` — `WFAssign` с `.ToList<String>()`, `WFForEach`
  по `List<String>`, `.Message` в выражениях) и RU Learning
  (`WFStringRegex`, `WFDataTableCreate`, `WFDataTableAddRow` — словарь, `WFWriteFile`,
  `WFSearchFile`, `WFReadText`).
- Проверено до передачи:
  1. `G:\PrimoLibrary\_tools\validate_ltw.py` по каталогу проекта: **0 FAIL, 0 WARN**
     (UTF-8 без BOM, CRLF, XML well-formed, GUID без дублей).
  2. Зеркальная копия логики `Main.ltw` на Python (`_tools\sim_parse_v2.py`) прогнана по
     тексту всех 19 счетов в 4 вариантах (фрагменты склеены / по строке × порядок
     визуальный / обратный): **76/76 запусков без ошибок**, собранный CSV идентичен
     эталону `_tools\expected_invoices.csv` (19 строк + заголовок).

## Замечания и открытые риски

- Открытие/запуск в Studio выполняет пользователь (лицензия Studio на машине владельца).
- Выражение сортировки (п. 8) — lambda внутри свойства `Data` встроенной `WFAssign`.
  Это **не** C#-скрипт и не узел `WFCSScript`; паттерн `OrderBy…ToList<String>()`
  подтверждён в REF (`KillAllProcesses.ltw`). Если движок откажется компилировать
  lambda, замена (не ломая принцип «только активности»): таблица файлов
  `WFDataTableCreate` + `WFDataTableSort` (`Dir=1`) + `WFForEach`
  с `DType=System.Data.DataRow` (итог по `Row["File"]`) — порядок и свойства узла
  подтверждены документацией и Learning.
- `WFSearchFile` пишет результат в `foundFiles` типа `String[]` (формат REF
  `ConfigSheets = "String[]"`); далее `WFAssign` переводит в `List<String>`
  (`.ToList<String>()` — паттерн REF). Если Studio всё же сообщит об ошибке
  преобразования типов именно на узле поиска, замена: `WFAssign`
  `foundFiles = System.IO.Directory.GetFiles(InputFolder, "*.pdf")`
  («чистый код» `WFSearchFile` из `02-activity-catalog.md`) — та же встроенная активность.
- Заголовок CSV: `WFDataTableToCsv` выводит строку заголовка из имён столбцов
  (стандартное поведение) — при первом запуске в Studio сверить первую строку
  `invoices.csv` с эталоном `_tools\expected_invoices.csv`.
- Если `WFStringRegex` при отсутствии совпадения оставляет переменную `null`,
  это закрыто тернарниками `String.IsNullOrEmpty(…)` (работают и для `null`, и для `""`).
- Версии сборок активностей — из реальных доноров того же класса; если Studio подтянет
  более новую версию при сохранении, поведение не меняется.
