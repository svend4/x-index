---
id: "sozialrecht-sachsen"
title: "Sozialrecht Sachsen"
kind: "plugin"
vendor: "уточнить"
cluster: "11-law-de-eu"
group: "процессы по делу"
summary: "Плагин из семи скиллов по социальному праву Саксонии: Bescheid, сроки, Widerspruch, Klage, персональный бюджет и проверка цитат."
status: "draft"
data_class: "unknown"
price: "unknown"
auth: "unknown"
hosting: "unknown"
languages: ["de"]
jurisdiction: "DE"
source_urls: ["raw://session/2026-11-10/inventory.json", "raw://evidence/sozialrecht-sachsen.md", "raw://session/2026-11-10/evidence/plugin-sozialrecht-sachsen-skills.txt", "raw://session/2026-12-05/evidence/fristen-py-excerpt.txt", "raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt", "raw://session/2026-12-05/evidence/nulegal-normtexte.txt", "raw://session/2026-11-10/evidence/nulegal-normtexte.txt"]
snapshot: "2026-12-05"
verified_on: null
updated: "2026-12-05"
tags: ["Саксония", "Sachsen", "SGB IX", "SGB XII", "персональный бюджет", "Persönliches Budget", "Eingliederungshilfe", "Hilfe zur Pflege", "Zitate-Gate", "Bescheid", "Widerspruch", "Klage", "Frist", "Fristenrechner", "Bekanntgabefiktion", "Jahresfrist", "Feiertage Sachsen"]
---

# Sozialrecht Sachsen

## Суть
- Плагин по социальному праву Саксонии: SGB IX и XII, персональный бюджет, Eingliederungshilfe и Hilfe zur Pflege [2].
- В составе расчёт сроков с саксонскими праздниками, анализ Bescheid, черновики Widerspruch и Klage, калькулятор расходов модели работодателя (Arbeitgebermodell) и Zitate-Gate [2][3].
- Заявлено поставщиком в описании скилла fristen: сроки считает скрипт `scripts/fristen.py`, а не модель [3].
- В сессии плагин включён, состав — семь скиллов [1].
- Проверены правила сроков в скрипте: тексты норм [17]–[25] и запуски скрипта [8]–[16]. Остальные части плагина в этой карточке не сверены.

## Для чего
- Подготовка к процессам по социальным делам в Саксонии: Bescheid, Widerspruch, Klage, персональный бюджет [1][2].
- Расчёт сроков с учётом саксонских праздников [2].
- Проверка норм и решений перед отправкой [2].
- Группа инвентаря: процессы по делу [1].
- нет данных о целевой аудитории инструмента.

## Возможности
- Заявлено поставщиком: детерминированный расчёт сроков с саксонскими праздниками [2].
- Анализ Bescheid [2].
- Черновики Widerspruch и Klage [2].
- Калькулятор расходов модели работодателя (Arbeitgebermodell) [2].
- Заявлено поставщиком: Zitate-Gate проверяет каждую норму и решение через коннекторы nu:legal и Zitierfest перед отправкой [2].
- Семь скиллов плагина (префикс `sozialrecht-sachsen:`), по описанию [3]:
  - `bescheid-analyse`: структурированный разбор Bescheid, Widerspruchsbescheid или письма Leistungsträger (Verfügungssatz, Rechtsgrundlagen, Fristen, Begründungslücken, fehlende Unterlagen, Angriffspunkte, nächste Schritte); в описании сначала псевдонимизация [3];
  - `fristen`: детерминированный расчёт сроков: Widerspruch (§ 84 SGG), Klage (§ 87 SGG), Berufung (§ 151 SGG), Jahresfrist (§ 66 Abs. 2 SGG), Bekanntgabefiktion (§ 37 Abs. 2 SGB X), § 64 SGG и саксонские праздники; в описании расчёт выполняется скриптом, а не по памяти [3];
  - `klage`: черновик Klage zum Sozialgericht против Widerspruchsbescheid (Anfechtungs-, Verpflichtungs-, Leistungsklage, §§ 54, 56 SGG): fristwahrende Klageschrift und Begründung, станции SG Dresden / Sächsisches LSG, обязательная проверка через zitate-gate [3];
  - `persoenliches-budget`: подготовка Persönliches Budget (§ 29 SGB IX): структура Bedarfsermittlung (§ 13 SGB IX), расчёт расходов модели работодателя (зарплата, взносы работодателя, замещение, сопутствующие расходы), сопоставление с бюджетом, проверка Zielvereinbarung (§ 29 Abs. 4 SGB IX); результаты предварительные [3];
  - `sozialrecht-manager`: точка входа плагина: относит запрос к подходящему скиллу, сначала проверяет связанные коннекторы правовых источников и соблюдает порядок Frist → Analyse → Entwurf → Zitate-Gate → Freigabe [3];
  - `widerspruch`: черновик Widerspruch против Bescheid (SGB IX/XII): fristwahrende Kurzfassung и begründete Fassung по шаблону плагина; обязательная проверка через zitate-gate перед отправкой [3];
  - `zitate-gate`: проверка цитат перед отправкой: существование норм и решений через Zitierfest, содержание и редакция через nu:legal, актуальность; затем атака со стороны противной стороны и scorecard [3].
- Что вычисляет скрипт `scripts/fristen.py` (код [4]–[7], вывод запусков [8]–[16]):
  - Срок Widerspruch и Klage — один месяц от Bekanntgabe, срок Berufung — один месяц от Zustellung [6][9]; тексты § 84 Abs. 1, § 87 Abs. 1–2 и § 151 Abs. 1 SGG называют те же даты [23][24][25].
  - Конец месячного срока — день с тем же числом, при его отсутствии — конец месяца; перенос с Sonnabend, Sonntag или праздника на следующий Werktag. Докстринг ссылается на § 64 Abs. 2–3 SGG [4][21]; пример вывода: 07.11.2026 → 07.12.2026 [9].
  - Bekanntgabefiktion для почты — четвёртый день после Aufgabe zur Post [5][9]. Если он приходится на Sonnabend, Sonntag или праздник, скрипт выводит два варианта — с переносом на Werktag и без него — и пишет, что перенос «ist umstritten» [9][10].
  - При заданном --zugang срок считается от него; если Zugang раньше четвёртого дня, скрипт добавляет вариант фикции [6][11].
  - Ветка --rbb fehlt — один год вместо месяца, от той же даты [6][15].
  - Итоговое поле massgeblich_konservativ — самое раннее Fristende из вариантов [7][12].
  - Внутренние ориентиры Vorfrist (7 Werktage) и Sicherheitsfrist (3 Werktage) скрипт вычисляет от конца срока [7].
  - Праздники Саксонии в докстринге: Reformationsfest 31.10, Buß- und Bettag «Mittwoch vor dem 23.11.»; Fronleichnam не включён [4][20].
  - Самотест `--selbsttest` (случаи A–G) прошёл при проверке карточки [8].

## Чем выделяется
- Заявляет, что источники берутся из коннекторов, а не из памяти модели [2].
- Мнение: вынос расчёта сроков в скрипт (а не в модель) снижает риск арифметических ошибок; правовые правила при этом заложены в код и требуют отдельной сверки (см. раздел Ограничения и риски).

## Ограничения и риски
- Версия 0.1.1 по манифесту [2].
- Zitate-Gate опирается на коннекторы nu:legal и Zitierfest, как заявлено поставщиком [2].
- нет данных о поведении плагина при недоступном коннекторе.
- Выдержка не описывает, какие данные уходят наружу при анализе Bescheid; класс данных не подтверждён [2]. Псевдонимизация заявлена как первый шаг [3]; состав данных после неё не описан [3].
- Ориентирован на Саксонию и социальное право (SGB IX/XII, SGG, § 37 SGB X) [2][3].
- Текст описания содержит указания: «Immer das Skript scripts/fristen.py ausführen, nie im Kopf rechnen» и «Pseudonymisierung zuerst» [3]. Карточка их не выполняет; скрипт запускался только для проверки этой карточки [8].
- Язык данных: немецкий, манифест и описания навыков на немецком языке [2][3]; язык интерфейса в выдержках не указан [2][3].

### Расхождения при сверке с текстами норм
- Jahresfrist (§ 66 Abs. 2 SGG). Текст нормы отсчитывает год от «seit Zustellung, Eröffnung oder Verkündung» [19]. Скрипт при --rbb fehlt считает год от той же даты, что и месяц: от фиктивной даты Bekanntgabe или от Zugang [6][15]. Для Berufung дата Zustellung есть и отсчёт идёт от неё [6][25]. Для Widerspruch входа Zustellung нет: при --zustellung скрипт пишет ошибку [14]; для Klage по коду так же [6].
- Мнение: если дата Zustellung отличается от даты Bekanntgabe, расчёт по Jahresfrist в скрипте не отражает текст нормы [14][15][19].
- Скрипт не учитывает исключения § 66 Abs. 2 SGG (höhere Gewalt; Belehrung, что Rechtsbehelf nicht gegeben sei) и не проверяет содержание Belehrung по § 66 Abs. 1 SGG (Sitz и Frist): вариант Rechtsbehelfsbelehrung задаёт пользователь [6][15][19].
- Основание начала срока в докстринге. Скрипт пишет «Lauf beginnt mit dem Tag nach Bekanntgabe/Zustellung» и ссылается на § 64 Abs. 1–3 SGG [4]. § 64 Abs. 1 SGG называет Zustellung, Eröffnung или Verkündung и не называет Bekanntgabe [21].
- § 26 Abs. 2 SGB X касается фристов, которые устанавливает Behörde [17]; Widerspruch и Klage установлены самим SGG [23][24]. Мнение: поэтому этот пункт к ним напрямую не применяется; день после Bekanntgabe по тексту норм даёт § 26 Abs. 1 SGB X с § 187 Abs. 1 BGB [17][22]. Применимость § 26 SGB X к срокам SGG — вопрос для юриста.
- Начало срока в выводе скрипта — на день после Bekanntgabe: 08.11.2026 для 07.11.2026 [9]. Результат совпадает с этим выводом, но ссылка в докстринге неточна [4][9].
- Перенос Bekanntgabefiktion на Werktag. Скрипт связывает его с § 26 Abs. 3 SGB X и пишет, что это «ist umstritten» [10][4]. Текст § 26 Abs. 3 SGB X касается конца срока: «Fällt das Ende einer Frist» [17]. Мнение: применение Abs. 3 к дате Bekanntgabe — спорный вопрос, который нужно проверить юристом [10][17].
- Ранний Zugang. Подсказка скрипта: «maßgeblich bleibt die Fiktion» [13]. Но в итоговом поле massgeblich_konservativ при том же вводе выбран более ранний срок варианта Zugang: 04.12.2026 вместо 07.12.2026 [12][11]. Подсказка и итог расходятся. Условие исключения в § 37 Abs. 2 S. 3 SGB X: «nicht oder zu einem späteren Zeitpunkt zugegangen ist» [18]; что следует при более раннем Zugang, в выдержке не указано [18].
- Электронная передача. § 37 Abs. 2 S. 2 SGB X и Abs. 2a описывают электронную передачу и Abruf [18]. Скрипт описывает фикцию только для почтовой передачи [5], а в ветках вычисления даты электронного случая нет [6].
- Bekanntgabe im Ausland и öffentliche Bekanntgabe. § 84 Abs. 1 SGG и § 87 Abs. 1 SGG называют для Bekanntgabe im Ausland срок в три месяца; § 87 Abs. 1 SGG называет год для öffentliche Bekanntgabe [23][24]. В коде таких ветвей нет [6].
- Праздники: дата Buß- und Bettag в тексте § 1 SächsSFG не указана [20]. Дата «Mittwoch vor dem 23.11.» взята из докстринга скрипта [4]; источник этой даты в выдержках не найден: нет данных.
- Ориентиры Vorfrist и Sicherheitsfrist скрипт выводит без ссылки на норму в коде [7]; нет данных о норме, которая их задаёт.
- Мнение: самотест [8] проверяет согласованность кода с правилами скрипта, а не правовой вывод.

## Когда не подходит
- Мнение: если дело относится к другой федеральной земле, саксонские праздники и ориентация на саксонскую практику не подойдут.
- Вопросы вне SGB IX/XII, социального процесса (SGG) и § 37 SGB X [2][3].
- Мнение: если дата Zustellung неизвестна или отличается от даты Bekanntgabe, если Rechtsbehelfsbelehrung сомнительна или Bescheid передан электронно, результат скрипта нельзя использовать без проверки юристом [6][14][18].

## Альтернативы
- [[legal-domain-manager]] — см. карточку.
- [[court-document-analyzer]] — см. карточку.
- [[zitierfest]] — см. карточку; zitate-gate проверяет через него существование норм и решений [3].

## Источники
1. инвентарь сессии: запись позиции (ListConnectors, ListSkills, системные уведомления), снимок 2026-11-10, сверка не проводилась — raw://session/2026-11-10/inventory.json
2. манифест плагина: название, версия, описание (начало файла), снимок 2026-11-10, сверка не проводилась — raw://evidence/sozialrecht-sachsen.md
3. описания скиллов плагина (поле description из файлов скиллов, дословно), снимок 2026-11-10, сверка не проводилась — raw://session/2026-11-10/evidence/plugin-sozialrecht-sachsen-skills.txt
4. скрипт fristen.py плагина: докстринг (строки 2–25 файла), снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-py-excerpt.txt
5. скрипт fristen.py: функция bekanntgabe_fiktion (строки 154–157 файла), снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-py-excerpt.txt
6. скрипт fristen.py: вычисление даты события и ветка Rechtsbehelfsbelehrung (строки 182–217 файла), снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-py-excerpt.txt
7. скрипт fristen.py: выбор консервативного срока, ориентиры Vorfrist и Sicherheitsfrist, список норм (строки 236–240 и 255 файла), снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-py-excerpt.txt
8. вывод запуска скрипта: --selbsttest (код выхода 0), снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
9. вывод запуска: --art widerspruch --post 2026-11-03, варианты Bekanntgabe, снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
10. вывод запуска: та же дата, подсказка о переносе Bekanntgabefiktion, снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
11. вывод запуска: --art widerspruch --post 2026-11-03 --zugang 2026-11-04, варианты, снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
12. вывод запуска: та же, итоговое поле massgeblich_konservativ, снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
13. вывод запуска: та же, подсказка о раннем Zugang, снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
14. вывод запуска: --art widerspruch --zustellung 2026-10-13 (ошибка ввода), снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
15. вывод запуска: --art widerspruch --zugang 2026-10-13 --rbb fehlt (Jahresfrist), снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
16. вывод запуска: та же, подсказка о Jahresfrist как правовом вопросе, снимок 2026-12-05 — raw://session/2026-12-05/evidence/fristen-run-2026-12-05.txt
17. nu:legal, § 26 SGB X, Abs. 1–3 (Stand 04.12.2026; CC BY 4.0; nicht-amtliche Lesefassung), снимок 2026-12-05 — raw://session/2026-12-05/evidence/nulegal-normtexte.txt
18. nu:legal, § 37 SGB X, Abs. 2 и 2a (Stand 04.12.2026; CC BY 4.0), снимок 2026-12-05 — raw://session/2026-12-05/evidence/nulegal-normtexte.txt
19. nu:legal, § 66 SGG, Abs. 1–2 (Stand 04.12.2026; CC BY 4.0), снимок 2026-12-05 — raw://session/2026-12-05/evidence/nulegal-normtexte.txt
20. nu:legal, § 1 SächsSFG, gesetzliche Feiertage (Stand 07.05.2025; CC BY 4.0), снимок 2026-12-05 — raw://session/2026-12-05/evidence/nulegal-normtexte.txt
21. nu:legal, § 64 SGG, Abs. 1–3 (Stand 10.11.2026; CC BY 4.0), снимок 2026-11-10 — raw://session/2026-11-10/evidence/nulegal-normtexte.txt
22. nu:legal, § 187 BGB, Abs. 1 (Stand 10.11.2026; CC BY 4.0), снимок 2026-11-10 — raw://session/2026-11-10/evidence/nulegal-normtexte.txt
23. nu:legal, § 84 SGG, Abs. 1 (Stand 10.11.2026; CC BY 4.0), снимок 2026-11-10 — raw://session/2026-11-10/evidence/nulegal-normtexte.txt
24. nu:legal, § 87 SGG, Abs. 1–2 (Stand 10.11.2026; CC BY 4.0), снимок 2026-11-10 — raw://session/2026-11-10/evidence/nulegal-normtexte.txt
25. nu:legal, § 151 SGG, Abs. 1 (Stand 10.11.2026; CC BY 4.0), снимок 2026-11-10 — raw://session/2026-11-10/evidence/nulegal-normtexte.txt

## Заявлено автором
Описание из манифеста [2] (фрагмент, дословно):
> Sozialrechtliche Praxis in Sachsen (SGB IX/XII, Persönliches Budget, Eingliederungshilfe, Hilfe zur Pflege)

Поле platform_description записи инвентаря [1], дословно:
> 7 скиллов по социальному праву Саксонии: анализ Bescheid, сроки, Widerspruch, Klage, персональный бюджет, проверка цитат

Пометка: обе цитаты — описание поставщика и каталога, а не проверенный факт. Сверка с текстами норм и запуски скрипта относятся только к правилам сроков (см. раздел Ограничения и риски); сверки самого плагина (скиллы, Zitate-Gate, коннекторы) не проводилось.
