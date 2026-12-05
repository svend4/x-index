<!-- Выдержки первоисточников для карточки sozialrecht-sachsen. Фрагменты дословные. Файл создаёт tools/wiki.py evidence; не править вручную. -->

## [1] инвентарь сессии: запись позиции (ListConnectors, ListSkills, системные уведомления)
- Снимок: 2026-11-10
- Фрагмент:

````text
    {"id": "sozialrecht-sachsen", "kind": "plugin", "cluster": "11-law-de-eu", "group": "процессы по делу", "name": "sozialrecht-sachsen", "vendor": "уточнить", "state": "enabled", "platform_description": "7 скиллов по социальному праву Саксонии: анализ Bescheid, сроки, Widerspruch, Klage, персональный бюджет, проверка цитат", "source": "список скиллов сессии"},
````

## [2] манифест плагина: название, версия, описание (начало файла)
- Снимок: 2026-11-10
- Фрагмент:

````text
{
  "name": "sozialrecht-sachsen",
  "displayName": "Sozialrecht Sachsen",
  "version": "0.1.1",
  "description": "Sozialrechtliche Praxis in Sachsen (SGB IX/XII, Persönliches Budget, Eingliederungshilfe, Hilfe zur Pflege): deterministischer Fristenrechner mit sächsischen Feiertagen, Bescheid-Analyse, Widerspruch- und Klage-Entwürfe, Kostenrechner Arbeitgebermodell und ein Zitate-Gate, das jede Norm und Entscheidung vor dem Versand über die Konnektoren nu:legal und Zitierfest prüft. Quellen kommen aus Konnektoren, nie aus dem Gedächtnis.",
````

## [3] описания скиллов плагина (поле description из файлов скиллов)
- Снимок: 2026-11-10
- Фрагмент:

````text
sozialrecht-sachsen:bescheid-analyse: Bescheid, Widerspruchsbescheid oder Schreiben eines Leistungsträgers (SGB IX/XII, Eingliederungshilfe, Persönliches Budget, Hilfe zur Pflege) strukturiert auswerten – Verfügungssatz, Rechtsgrundlagen, Fristen, Begründungslücken, fehlende Unterlagen, Angriffspunkte, nächste Schritte. Pseudonymisierung zuerst. Use when a Bescheid is pasted or attached, or on "analysiere den Bescheid", "was steht da drin", "worauf kann ich mich stützen", "разбери решение ведомства", "analyze this decision".
sozialrecht-sachsen:fristen: Fristen im sozialrechtlichen Verfahren deterministisch berechnen (Widerspruch § 84 SGG, Klage § 87 SGG, Berufung § 151 SGG, Jahresfrist § 66 Abs. 2 SGG) mit Bekanntgabefiktion § 37 Abs. 2 SGB X (vierter Tag), § 64 SGG und den gesetzlichen Feiertagen Sachsens (Buß- und Bettag, Reformationsfest). Immer das Skript scripts/fristen.py ausführen, nie im Kopf rechnen. Use when the user asks about a Frist, Fristende, Widerspruchsfrist, Klagefrist, Bekanntgabe, Zustellung, "bis wann", "срок обжалования", "рассчитай срок", "deadline for Widerspruch".
sozialrecht-sachsen:klage: Klage zum Sozialgericht (Anfechtungs-, Verpflichtungs-, Leistungsklage, §§ 54, 56 SGG) gegen einen Widerspruchsbescheid entwerfen – fristwahrende Klageschrift und Begründung aus references/vorlagen/klage.md, Prozessstation SG Dresden / Sächsisches LSG, Pflichtdurchlauf zitate-gate. Use on "Klage erheben", "Klageschrift", "zum Sozialgericht", "подать иск в социальный суд", "file a claim with the Sozialgericht".
sozialrecht-sachsen:persoenliches-budget: Persönliches Budget (§ 29 SGB IX) vorbereiten – Bedarfsermittlung strukturieren (§ 13 SGB IX, Lebensbereiche, Stundenplan), Arbeitgebermodell-Kosten mit scripts/budget.py rechnen (Lohn, Arbeitgeberanteile, Vertretung, Nebenkosten), Gegenüberstellung zum bewilligten Budget, Zielvereinbarung (§ 29 Abs. 4 SGB IX) prüfen. Ergebnisse sind vorläufig. Use on "Persönliches Budget", "Arbeitgebermodell", "Assistenzstunden", "Budget zu niedrig", "Zielvereinbarung", "персональный бюджет", "personal budget calculation".
sozialrecht-sachsen:sozialrecht-manager: Einstieg und Lotse des Plugins sozialrecht-sachsen – ordnet ein Anliegen (Bescheid erhalten, Frist, Widerspruch, Klage, Persönliches Budget, Zitate prüfen) dem passenden Skill zu, prüft zuerst die verbundenen Rechtsquellen-Konnektoren und hält die Reihenfolge ein (Frist → Analyse → Entwurf → Zitate-Gate → Freigabe). Use on general requests like "ich habe einen Bescheid bekommen", "was tun", "Hilfe mit SGB IX", "wie gehe ich vor", "что делать с решением", "help with a German social law decision", or when unsure which skill fits.
sozialrecht-sachsen:widerspruch: Widerspruch gegen einen Bescheid im Sozialrecht (SGB IX/XII) entwerfen – fristwahrende Kurzfassung und begründete Fassung aus der Vorlage references/vorlagen/widerspruch.md, mit Pflichtdurchlauf durch zitate-gate vor dem Versand. Use on "Widerspruch schreiben", "Widerspruch einlegen", "Entwurf Widerspruch", "составь возражение", "draft an objection against the Bescheid".
sozialrecht-sachsen:zitate-gate: Citation-Gate für ausgehende Schriftsätze im Sozialrecht – jede Norm und Entscheidung vor dem Versand in drei Schritten prüfen (Existenz über Zitierfest, Inhalt und Stand über nu:legal, Aktualität), dann Angriff der Gegenseite und Scorecard. Use before any Widerspruch, Klage, Antrag or Stellungnahme leaves the practice; on "prüfe die Zitate", "Fundstellen prüfen", "stimmen die Paragraphen", "проверь ссылки на нормы", "citation check", "ist das versandfertig".
````

## [4] скрипт fristen.py плагина: докстринг (правила расчёта сроков, праздники Саксонии)
- Снимок: 2026-12-05
- Фрагмент:

````text
"""fristen.py – Fristenrechner für das sozialrechtliche Verfahren (Sachsen).

Nur Standardbibliothek. Ändert nichts, rechnet nur.

Rechenregeln (Wortlaut geprüft am 09.11.2026 über nu:legal, siehe references/anker-normen.md):
  * Bekanntgabefiktion: § 37 Abs. 2 S. 1 SGB X – ein schriftlicher Verwaltungsakt gilt am
    VIERTEN Tag nach der Aufgabe zur Post als bekannt gegeben; S. 3: nicht, wenn er später
    zugegangen ist (dann zählt der tatsächliche Zugang).
  * Widerspruch: § 84 Abs. 1 S. 1 SGG – binnen eines Monats nach Bekanntgabe.
  * Klage: § 87 Abs. 1 S. 1, Abs. 2 SGG – binnen eines Monats nach Bekanntgabe des Widerspruchsbescheids.
  * Berufung: § 151 Abs. 1 SGG – innerhalb eines Monats nach Zustellung des Urteils.
  * Fristberechnung: § 64 Abs. 1–3 SGG – Lauf beginnt mit dem Tag nach Bekanntgabe/Zustellung;
    Monatsfrist endet mit Ablauf des Tages, der nach Zahl dem Ereignistag entspricht, fehlt der
    Tag, mit dem Monat; Ende an Sonnabend/Sonntag/Feiertag → nächster Werktag.
  * Fehlende oder unrichtige Rechtsbehelfsbelehrung: § 66 Abs. 2 SGG – ein Jahr.
  * Verschiebung der Bekanntgabefiktion selbst, wenn der 4. Tag auf ein Wochenende/einen
    Feiertag fällt: in der Praxis verbreitet über § 26 Abs. 3 SGB X; der Rechner gibt BEIDE
    Lesarten aus und empfiehlt das frühere Fristende (konservativ).

Gesetzliche Feiertage in Sachsen (§ 1 Abs. 1 SächsSFG, Wortlaut geprüft 09.11.2026, Stand 07.05.2025):
Neujahr, Karfreitag, Ostermontag, Tag der Arbeit, Christi Himmelfahrt, Pfingstmontag, Tag der
Deutschen Einheit, Reformationsfest (31.10.), Buß- und Bettag (Mittwoch vor dem 23.11.), 1. und
2. Weihnachtstag. Fronleichnam gilt nur in den durch Rechtsverordnung bestimmten Regionen und ist
daher NICHT enthalten; mit --feiertag JJJJ-MM-TT lassen sich zusätzliche Tage angeben.
````

## [5] скрипт fristen.py: функция Bekanntgabefiktion (четвёртый день после Aufgabe zur Post, перенос на Werktag)
- Снимок: 2026-12-05
- Фрагмент:

````text
def bekanntgabe_fiktion(post: dt.date, extra: set) -> dict:
    """§ 37 Abs. 2 S. 1 SGB X: vierter Tag nach Aufgabe zur Post."""
    vierter = post + dt.timedelta(days=4)
    verschoben = naechster_werktag(vierter, extra)
````

## [6] скрипт fristen.py: дата события (Zustellung, Zugang, Aufgabe zur Post) и ветка Rechtsbehelfsbelehrung
- Снимок: 2026-12-05
- Фрагмент:

````text
    if regel["ereignis"] == "zustellung":
        if not zustellung:
            raise ValueError("Für diese Fristart ist --zustellung (Datum der Zustellung) anzugeben.")
        ereignisse["zustellung"] = zustellung
        grundlage = "Zustellung des Urteils (§ 151 Abs. 1 SGG); Fristlauf ab dem Folgetag (§ 64 Abs. 1 SGG)"
    else:
        if zugang:
            ereignisse["bekanntgabe_tatsaechlicher_zugang"] = zugang
            grundlage = ("tatsächlicher Zugang (§ 37 Abs. 2 S. 3 SGB X: die Fiktion gilt nicht, wenn der "
                         "Verwaltungsakt später zugegangen ist)")
            if post and zugang < post + dt.timedelta(days=4):
                hinweise.append("Der angegebene Zugang liegt vor dem vierten Tag nach Aufgabe zur Post; "
                                "maßgeblich bleibt die Fiktion (§ 37 Abs. 2 S. 1 SGB X). Beide Varianten ausgegeben.")
                fik = bekanntgabe_fiktion(post, extra)
                ereignisse["bekanntgabe_fiktion_4_tag"] = dt.date.fromisoformat(fik["vierter_tag"])
        elif post:
            fik = bekanntgabe_fiktion(post, extra)
            ereignisse["bekanntgabe_fiktion_4_tag"] = dt.date.fromisoformat(fik["vierter_tag"])
            if fik["verschoben_auf_werktag"]:
                ereignisse["bekanntgabe_fiktion_verschoben"] = dt.date.fromisoformat(fik["verschoben_auf_werktag"])
                hinweise.append("Der vierte Tag nach Aufgabe zur Post ist kein Werktag. Ob sich die Bekanntgabefiktion "
                                "auf den nächsten Werktag verschiebt (§ 26 Abs. 3 SGB X), ist umstritten; der Rechner "
                                "zeigt beide Lesarten. Für die Fristwahrung ist das FRÜHERE Fristende maßgeblich.")
            grundlage = "Bekanntgabefiktion: vierter Tag nach Aufgabe zur Post (§ 37 Abs. 2 S. 1 SGB X)"
            hinweise.append("Das Datum der Aufgabe zur Post ist oft nicht das Bescheiddatum. Ohne Nachweis (Poststempel, "
                            "Absendevermerk) vom Bescheiddatum rechnen und das Ergebnis als 'frühestens' behandeln.")
        else:
            raise ValueError("Für diese Fristart ist --post (Aufgabe zur Post) oder --zugang (tatsächlicher Zugang) anzugeben.")

    varianten = []
    for bez, ereignis in ereignisse.items():
        if rbb == "fehlt":
            ende_roh = jahresfrist_ende(ereignis)
            frist_text = "ein Jahr (§ 66 Abs. 2 SGG: Rechtsbehelfsbelehrung unterblieben oder unrichtig)"
        else:
            ende_roh = monatsfrist_ende(ereignis, regel["monate"])
````

## [7] скрипт fristen.py: выбор консервативного срока, внутренние ориентиры, список норм в результате
- Снимок: 2026-12-05
- Фрагмент:

````text
    # konservativ: frühestes Fristende
    fruehestes = min(varianten, key=lambda v: v["fristende"])
    fristende = dt.date.fromisoformat(fruehestes["fristende"])
    vorfrist = werktage_zurueck(fristende, 7, extra)
    sicher = werktage_zurueck(fristende, 3, extra)
        "normen": [regel["norm"], "§ 64 Abs. 1–3 SGG", "§ 37 Abs. 2 SGB X"] + (["§ 66 Abs. 2 SGG"] if rbb == "fehlt" else []),
````

## [8] запуск скрипта: --selbsttest (результат и код выхода)
- Снимок: 2026-12-05
- Фрагмент:

````text
$ fristen.py --selbsttest
Selbsttest bestanden: Kalender (Ostern, Buß- und Bettag, Reformationsfest) und 7 Fristfälle A–G.
[код выхода: 0]
````

## [9] запуск скрипта: Widerspruch, Aufgabe zur Post 03.11.2026, варианты Bekanntgabe
- Снимок: 2026-12-05
- Фрагмент:

````text
  "varianten": [
    {
      "ereignis": "bekanntgabe_fiktion_4_tag",
      "ereignis_datum": "2026-11-07",
      "ereignis_wochentag": "Sonnabend",
      "fristbeginn": "2026-11-08",
      "frist": "Widerspruch binnen eines Monats nach Bekanntgabe des Verwaltungsakts (§ 84 Abs. 1 S. 1 SGG)",
      "fristende_rechnerisch": "2026-12-07",
      "fristende_rechnerisch_wochentag": "Montag",
      "fristende_feiertag_oder_wochenende": null,
      "fristende": "2026-12-07",
      "fristende_wochentag": "Montag",
      "verschoben_nach_64_abs_3_sgg": false
    },
    {
      "ereignis": "bekanntgabe_fiktion_verschoben",
      "ereignis_datum": "2026-11-09",
      "ereignis_wochentag": "Montag",
      "fristbeginn": "2026-11-10",
      "frist": "Widerspruch binnen eines Monats nach Bekanntgabe des Verwaltungsakts (§ 84 Abs. 1 S. 1 SGG)",
      "fristende_rechnerisch": "2026-12-09",
      "fristende_rechnerisch_wochentag": "Mittwoch",
      "fristende_feiertag_oder_wochenende": null,
      "fristende": "2026-12-09",
      "fristende_wochentag": "Mittwoch",
      "verschoben_nach_64_abs_3_sgg": false
    }
  ],
````

## [10] запуск скрипта: подсказка о переносе Bekanntgabefiktion
- Снимок: 2026-12-05
- Фрагмент:

````text
    "Der vierte Tag nach Aufgabe zur Post ist kein Werktag. Ob sich die Bekanntgabefiktion auf den nächsten Werktag verschiebt (§ 26 Abs. 3 SGB X), ist umstritten; der Rechner zeigt beide Lesarten. Für die Fristwahrung ist das FRÜHERE Fristende maßgeblich.",
````

## [11] запуск скрипта: тот же случай с Zugang 04.11.2026, варианты
- Снимок: 2026-12-05
- Фрагмент:

````text
  "varianten": [
    {
      "ereignis": "bekanntgabe_tatsaechlicher_zugang",
      "ereignis_datum": "2026-11-04",
      "ereignis_wochentag": "Mittwoch",
      "fristbeginn": "2026-11-05",
      "frist": "Widerspruch binnen eines Monats nach Bekanntgabe des Verwaltungsakts (§ 84 Abs. 1 S. 1 SGG)",
      "fristende_rechnerisch": "2026-12-04",
      "fristende_rechnerisch_wochentag": "Freitag",
      "fristende_feiertag_oder_wochenende": null,
      "fristende": "2026-12-04",
      "fristende_wochentag": "Freitag",
      "verschoben_nach_64_abs_3_sgg": false
    },
    {
      "ereignis": "bekanntgabe_fiktion_4_tag",
      "ereignis_datum": "2026-11-07",
      "ereignis_wochentag": "Sonnabend",
      "fristbeginn": "2026-11-08",
      "frist": "Widerspruch binnen eines Monats nach Bekanntgabe des Verwaltungsakts (§ 84 Abs. 1 S. 1 SGG)",
      "fristende_rechnerisch": "2026-12-07",
      "fristende_rechnerisch_wochentag": "Montag",
      "fristende_feiertag_oder_wochenende": null,
      "fristende": "2026-12-07",
      "fristende_wochentag": "Montag",
      "verschoben_nach_64_abs_3_sgg": false
    }
  ],
````

## [12] запуск скрипта: massgeblich_konservativ при Zugang 04.11.2026
- Снимок: 2026-12-05
- Фрагмент:

````text
  "massgeblich_konservativ": {
    "fristende": "2026-12-04",
    "wochentag": "Freitag",
    "aus_variante": "bekanntgabe_tatsaechlicher_zugang",
````

## [13] запуск скрипта: подсказка о раннем Zugang
- Снимок: 2026-12-05
- Фрагмент:

````text
    "Der angegebene Zugang liegt vor dem vierten Tag nach Aufgabe zur Post; maßgeblich bleibt die Fiktion (§ 37 Abs. 2 S. 1 SGB X). Beide Varianten ausgegeben.",
````

## [14] запуск скрипта: --zustellung для Widerspruch (ошибка ввода)
- Снимок: 2026-12-05
- Фрагмент:

````text
$ fristen.py --art widerspruch --zustellung 2026-10-13 --heute 2026-12-05
{"fehler": "Für diese Fristart ist --post (Aufgabe zur Post) oder --zugang (tatsächlicher Zugang) anzugeben."}
[код выхода: 2]
````

## [15] запуск скрипта: Jahresfrist при --rbb fehlt, Zugang 13.10.2026
- Снимок: 2026-12-05
- Фрагмент:

````text
{
  "rechner": "fristen.py 0.1.0",
  "fristart": "widerspruch",
  "rechtsgrundlage_fristlauf": "tatsächlicher Zugang (§ 37 Abs. 2 S. 3 SGB X: die Fiktion gilt nicht, wenn der Verwaltungsakt später zugegangen ist)",
  "normen": [
    "§ 84 Abs. 1 S. 1 SGG",
    "§ 64 Abs. 1–3 SGG",
    "§ 37 Abs. 2 SGB X",
    "§ 66 Abs. 2 SGG"
  ],
  "stand_normpruefung": "2026-11-09",
  "land": "Sachsen (gesetzliche Feiertage landesweit; Fronleichnam nicht enthalten)",
  "zusaetzliche_feiertage": [],
  "varianten": [
    {
      "ereignis": "bekanntgabe_tatsaechlicher_zugang",
      "ereignis_datum": "2026-10-13",
      "ereignis_wochentag": "Dienstag",
      "fristbeginn": "2026-10-14",
      "frist": "ein Jahr (§ 66 Abs. 2 SGG: Rechtsbehelfsbelehrung unterblieben oder unrichtig)",
      "fristende_rechnerisch": "2027-10-13",
      "fristende_rechnerisch_wochentag": "Mittwoch",
      "fristende_feiertag_oder_wochenende": null,
      "fristende": "2027-10-13",
      "fristende_wochentag": "Mittwoch",
      "verschoben_nach_64_abs_3_sgg": false
    }
  ],
  "massgeblich_konservativ": {
    "fristende": "2027-10-13",
    "wochentag": "Mittwoch",
    "aus_variante": "bekanntgabe_tatsaechlicher_zugang",
````

## [16] запуск скрипта: подсказка о Jahresfrist как правовом вопросе
- Снимок: 2026-12-05
- Фрагмент:

````text
    "Jahresfrist nur, wenn die Belehrung tatsächlich fehlt oder unrichtig ist – das ist eine Rechtsfrage, die geprüft werden muss. Im Zweifel die Monatsfrist wahren.",
````

## [17] nu:legal, § 26 SGB X, Abs. 1–3 (Stand 04.12.2026)
- Снимок: 2026-12-05
- Фрагмент:

````text
(1) Für die Berechnung von Fristen und für die Bestimmung von Terminen gelten die §§ 187 bis 193 des Bürgerlichen Gesetzbuches entsprechend, soweit nicht durch die Absätze 2 bis 5 etwas anderes bestimmt ist.
(2) Der Lauf einer Frist, die von einer Behörde gesetzt wird, beginnt mit dem Tag, der auf die Bekanntgabe der Frist folgt, außer wenn dem Betroffenen etwas anderes mitgeteilt wird.
(3) Fällt das Ende einer Frist auf einen Sonntag, einen gesetzlichen Feiertag oder einen Sonnabend, endet die Frist mit dem Ablauf des nächstfolgenden Werktages. Dies gilt nicht, wenn dem Betroffenen unter Hinweis auf diese Vorschrift ein bestimmter Tag als Ende der Frist mitgeteilt worden ist.
````

## [18] nu:legal, § 37 SGB X, Abs. 2 и 2a (Stand 04.12.2026)
- Снимок: 2026-12-05
- Фрагмент:

````text
(2) Ein schriftlicher Verwaltungsakt, der im Inland durch die Post übermittelt wird, gilt am vierten Tag nach der Aufgabe zur Post als bekannt gegeben. Ein Verwaltungsakt, der im Inland oder Ausland elektronisch übermittelt wird, gilt am vierten Tag nach der Absendung als bekannt gegeben. Dies gilt nicht, wenn der Verwaltungsakt nicht oder zu einem späteren Zeitpunkt zugegangen ist; im Zweifel hat die Behörde den Zugang des Verwaltungsaktes und den Zeitpunkt des Zugangs nachzuweisen.
(2a) Mit Einwilligung des Beteiligten können elektronische Verwaltungsakte bekannt gegeben werden, indem sie dem Beteiligten zum Abruf über öffentlich zugängliche Netze bereitgestellt werden. Die Einwilligung kann jederzeit mit Wirkung für die Zukunft widerrufen werden. Die Behörde hat zu gewährleisten, dass der Abruf nur nach Authentifizierung der berechtigten Person möglich ist und der elektronische Verwaltungsakt von ihr gespeichert werden kann. Ein zum Abruf bereitgestellter Verwaltungsakt gilt am vierten Tag nach Absendung der elektronischen Benachrichtigung über die Bereitstellung des Verwaltungsaktes an die abrufberechtigte Person als bekannt gegeben. Im Zweifel hat die Behörde den Zugang der Benachrichtigung nachzuweisen. Kann die Behörde den von der abrufberechtigten Person bestrittenen Zugang der Benachrichtigung nicht nachweisen, gilt der Verwaltungsakt an dem Tag als bekannt gegeben, an dem die abrufberechtigte Person den Verwaltungsakt abgerufen hat. Das Gleiche gilt, wenn die abrufberechtigte Person unwiderlegbar vorträgt, die Benachrichtigung nicht innerhalb von vier Tagen nach der Absendung erhalten zu haben. Die Möglichkeit einer erneuten Bereitstellung zum Abruf oder der Bekanntgabe auf andere Weise bleibt unberührt.
````

## [19] nu:legal, § 66 SGG, Abs. 1–2 (Stand 04.12.2026)
- Снимок: 2026-12-05
- Фрагмент:

````text
(1) Die Frist für ein Rechtsmittel oder einen anderen Rechtsbehelf beginnt nur dann zu laufen, wenn der Beteiligte über den Rechtsbehelf, die Verwaltungsstelle oder das Gericht, bei denen der Rechtsbehelf anzubringen ist, den Sitz und die einzuhaltende Frist schriftlich oder elektronisch belehrt worden ist.
(2) Ist die Belehrung unterblieben oder unrichtig erteilt, so ist die Einlegung des Rechtsbehelfs nur innerhalb eines Jahres seit Zustellung, Eröffnung oder Verkündung zulässig, außer wenn die Einlegung vor Ablauf der Jahresfrist infolge höherer Gewalt unmöglich war oder eine schriftliche oder elektronische Belehrung dahin erfolgt ist, daß ein Rechtsbehelf nicht gegeben sei. § 67 Abs. 2 gilt für den Fall höherer Gewalt entsprechend.
````

## [20] nu:legal, § 1 SächsSFG, gesetzliche Feiertage (Stand 07.05.2025)
- Снимок: 2026-12-05
- Фрагмент:

````text
(1) Gesetzliche Feiertage sind:
Neujahr (1. Januar),
Karfreitag,
Ostermontag,
Tag der Arbeit (1. Mai),
Christi Himmelfahrt,
Pfingstmontag,
Fronleichnam (nur in den vom Staatsministerium des Innern durch Rechtsverordnung bestimmten Regionen),
Tag der Deutschen Einheit (3. Oktober),
Reformationsfest (31. Oktober),
Buß- und Bettag,
1. Weihnachtstag (25. Dezember),
2. Weihnachtstag (26. Dezember).
(2) Die gesetzlichen Feiertage sind Feiertage im Sinne bundes- und landesrechtlicher Vorschriften.
````

## [21] nu:legal, § 64 SGG, Abs. 1–3 (Stand 10.11.2026)
- Снимок: 2026-11-10
- Фрагмент:

````text
(1) Der Lauf einer Frist beginnt, soweit nichts anderes bestimmt ist, mit dem Tag nach der Zustellung oder, wenn diese nicht vorgeschrieben ist, mit dem Tag nach der Eröffnung oder Verkündung.
(2) Eine nach Tagen bestimmte Frist endet mit dem Ablauf ihres letzten Tages, eine nach Wochen oder Monaten bestimmte Frist mit dem Ablauf desjenigen Tages der letzten Woche oder des letzten Monats, welcher nach Benennung oder Zahl dem Tag entspricht, in den das Ereignis oder der Zeitpunkt fällt. Fehlt dem letzten Monat der entsprechende Tag, so endet die Frist mit dem Monat.
(3) Fällt das Ende einer Frist auf einen Sonntag, einen gesetzlichen Feiertag oder einen Sonnabend, so endet die Frist mit Ablauf des nächsten Werktags.
````

## [22] nu:legal, § 187 BGB, Abs. 1 (Stand 10.11.2026)
- Снимок: 2026-11-10
- Фрагмент:

````text
(1) Ist für den Anfang einer Frist ein Ereignis oder ein in den Lauf eines Tages fallender Zeitpunkt maßgebend, so wird bei der Berechnung der Frist der Tag nicht mitgerechnet, in welchen das Ereignis oder der Zeitpunkt fällt.
````

## [23] nu:legal, § 84 SGG, Abs. 1 (Stand 10.11.2026)
- Снимок: 2026-11-10
- Фрагмент:

````text
(1) Der Widerspruch ist binnen eines Monats, nachdem der Verwaltungsakt dem Beschwerten bekanntgegeben worden ist, schriftlich, in elektronischer Form nach § 36a Absatz 2 des Ersten Buches Sozialgesetzbuch, schriftformersetzend nach § 36a Absatz 2a des Ersten Buches Sozialgesetzbuch und § 9a Absatz 5 des Onlinezugangsgesetzes oder zur Niederschrift bei der Stelle einzureichen, die den Verwaltungsakt erlassen hat. Die Frist beträgt bei Bekanntgabe im Ausland drei Monate.
````

## [24] nu:legal, § 87 SGG, Abs. 1–2 (Stand 10.11.2026)
- Снимок: 2026-11-10
- Фрагмент:

````text
(1) Die Klage ist binnen eines Monats nach Bekanntgabe des Verwaltungsakts zu erheben. Die Frist beträgt bei Bekanntgabe im Ausland drei Monate. Bei einer öffentlichen Bekanntgabe nach § 85 Abs. 4 beträgt die Frist ein Jahr. Die Frist beginnt mit dem Tag zu laufen, an dem seit dem Tag der letzten Veröffentlichung zwei Wochen verstrichen sind.
(2) Hat ein Vorverfahren stattgefunden, so beginnt die Frist mit der Bekanntgabe des Widerspruchsbescheids.
````

## [25] nu:legal, § 151 SGG, Abs. 1 (Stand 10.11.2026)
- Снимок: 2026-11-10
- Фрагмент:

````text
(1) Die Berufung ist bei dem Landessozialgericht innerhalb eines Monats nach Zustellung des Urteils schriftlich oder zu Protokoll des Urkundsbeamten der Geschäftsstelle einzulegen.
````
