# Primo-проект «PdfInvoiceToCsv»

Прочитать **все PDF-файлы** счетов из входной папки и сформировать **один общий CSV-файл**.

Вход: `G:\PdfInvoiceToCsv\input_data\Invoice # 6.pdf` … `Invoice # 24.pdf` (19 файлов).
Выход: `G:\PdfInvoiceToCsv\output\invoices.csv` (разделитель — **точка с запятой**, кодировка **utf-8**).

## Состав проекта

```
PdfInvoiceToCsv\
├── project.ltp            — файл проекта (открывать в Studio именно его)
├── Main.ltw               — основной процесс (последовательность, WorkflowType 0)
├── ParseInvoice.ltw       — подпроцесс: разбор одного счёта (C#-скрипт)
├── input_data\            — входные PDF (уже заполнена)
├── output\                — сюда пишется invoices.csv (создаётся процессом сам)
├── README.md
└── _tools\                — сервисные скрипты разработки (не часть процесса):
    ├── gen_project.py     — генератор project.ltp / Main.ltw / ParseInvoice.ltw
    ├── sim_parse.py       — зеркальная копия C#-логики парсинга (Python) + прогон по всем счётам
    ├── pdf_extract.py     — извлекатель текста из PDF (stdlib, для проверки входных данных)
    ├── extract_all.py     → all_invoices.txt — полный текст всех 19 счетов
    ├── check_tree.py      — дамп дерева узлов сгенерированных .ltw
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
- Запись, содержащую разделитель/кавычки, `WFDataTableToCsv` экранирует сам.

## Как устроено

`Main.ltw` (14 шагов, каждая активность — свой узел):

1. `WFAssign` — `InputFolder` из `in_InputFolder` (пусто → путь по умолчанию).
2. `WFAssign` — `OutputCsvFile` из `in_OutputCsvFile` (пусто → путь по умолчанию).
3. `WFAddToLog` — лог старта.
4. `WFAssign` — каталог вывода = `Path.GetDirectoryName(OutputCsvFile)`.
5. `WFCreateDirectory` — создать каталог вывода.
6. `WFSearchFile` — `*.pdf` во входной папке → `PdfFiles` (`string[]`).
7. `WFCSScript` — сортировка `PdfFiles` по номеру `# N` из имени файла.
8. `WFIf` нет файлов → `WFAddToLog` (ошибка) + `WFExitSequence` (выход без CSV).
9. `WFDataTableCreate` — таблица `dt_Invoices` с 6 столбцами (как заголовки CSV).
10. `WFForEach` по `PdfFiles` (итератор `PdfFile`):
    - `WFAddToLog` — какой файл обрабатывается;
    - `WFTryCatch` (исключение в `ParseError`):
      - **Try**: `WFReadText` (PDF → `PdfText`) → `WFSequenceLink` в
        `ParseInvoice.ltw` (маппинг: `in_PdfFile←PdfFile`, `in_PdfText←PdfText`,
        `io_dt_Invoices←dt_Invoices` IN_OUT) → `WFAddToLog` (успех, счётчик строк);
      - **Catch**: `WFAddToLog` (ошибка: файл + `ParseError.Message`) — **обработка
        продолжается с следующим файлом**.
11. `WFIf` таблица пуста → `WFAddToLog` (ошибка) + `WFThrow` (остановка: CSV не создан).
12. `WFDataTableToCsv` — таблица → строка `CsvText` (разделитель `;`).
13. `WFWriteFile` — запись `invoices.csv` (utf-8).
14. `WFAddToLog` — итог (файлов / строк / путь).

`ParseInvoice.ltw` — один `WFCSScript` (вся логика извлечения — в нём):

- строки текста (в любом порядке — **визуальном или потоковом**);
- метки полей: `Bill To`, `Date`, `Due Date`, `PO Number`, `Total`, `INVOICE`;
- значение берётся рядом с меткой (та же строка или соседние строки в обе стороны),
  поэтому порядок строк из `WFReadText` не важен;
- валидация каждого поля (ФИО, год 1900–2099, дата `dd/mm/yyyy [hh:mm:ss]`,
  номер — число, сумма — `N NNN,NN` без пробелов); при нарушении —
  `throw new BusinessRuleException("…: " + in_PdfFile)` (ловится Try-Catch в Main);
- строка добавляется в `io_dt_Invoices` **по именам столбцов**
  (`row["Компания"] = …` — порядок столбцов не влияет на корректность).

## Политика ошибок

| Ситуация | Поведение |
|---|---|
| PDF-файлов нет | лог-ошибка + выход (процесс завершается без CSV) |
| один файл не читается / не разбирается | лог-ошибка (файл + причина), **остальные файлы обрабатываются** |
| не удалось разобрать ни один файл | лог-ошибка + `WFThrow` (CSV не создаётся) |

## Проектирование и проверка

- Формат `.ltw`/`project.ltp` — по `G:\PrimoLibrary\01-ltw-format.md`; методология —
  `04-design-patterns.md`; валидация — `05-validation.md`. Готовые решения задач не
  использовались: структура и C# написаны под эту задачу заново.
- Свойства узлов скопированы из **реальных** блоков: REF 1.0.6.1
  (`G:\PrimoFramework\frame\reframework\`) — для `LTools.Workflow` 1.0.6.1
  (WFAssign, WFIf, WFTryCatch, WFForEach, WFSequenceLink, WFAddToLog, WFCSScript),
  Learning — для `LTools.Data` / `LTools.Office` активностей (версии 1.0.3.1 / 1.0.2.1).
- Проверено до передачи:
  1. `G:\PrimoLibrary\_tools\validate_ltw.py` по каталогу проекта:
     **0 FAIL, 0 WARN** (UTF-8 без BOM, CRLF, XML well-formed, GUID без дублей).
  2. Зеркальная копия C#-логики парсинга на Python (`_tools\sim_parse.py`) прогнана по
     тексту всех 19 счетов в 4 вариантах (фрагменты склеены / по строке × порядок
     строк визуальный / обратный): **76/76 запусков** дают эталонные значения
     (`_tools\expected_invoices.csv`).

## Замечания

- Итоговую открытие/запуск в Studio выполняет пользователь (лицензия Studio на
  машине владельца).
- Заголовок CSV: `WFDataTableToCsv` выводит строку заголовка из имён столбцов
  таблицы (стандартное поведение активности) — при первом запуске в Studio
  проверить первую строку `invoices.csv`.
- Версии сборок активностей взяты из реальных доноров того же класса; если Studio
  подтянет более новую версию при сохранении, поведение не меняется.
