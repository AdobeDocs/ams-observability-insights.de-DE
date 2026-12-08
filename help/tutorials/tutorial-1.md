---
title: 'Tutorial 1: Erste Abfragen'
description: Schreiben Sie Ihre ersten SQL-Abfragen mit der Observability Insights-Telemetrie.
source-git-commit: 09c8edf64e744ff0c16acd0d5905fc6796490f82
workflow-type: tm+mt
source-wordcount: '549'
ht-degree: 0%
---

## Tutorial 1: Erste Abfragen {#tutorial-1-your-first-queries}

Willkommen bei SQL. In diesem Tutorial schreiben Sie Ihre ersten Abfragen, steuern das Zeitfenster, zeichnen Trends auf, filtern und gruppieren die Ergebnisse und legen Ihr erstes Diagramm auf einem Dashboard ab. Jeder Schritt baut auf dem vorherigen auf.

### Voraussetzungen

- Sie benötigen Zugriff auf Observability Insights und mindestens einen Kunden-Mandanten, der Traces oder Metriken sendet.
- Select hat diesen **Kunden** im Mandantenumschalter gefunden. SQL wird nicht ausgeführt, während **Alle Konten** ausgewählt sind.
- Öffnen Sie **Erkunden** und wechseln Sie zur Registerkarte **SQL**. Verwenden Sie **Ausführen** (⌘/Strg + Eingabetaste) nach jeder Abfrage.

### Ereignisse mit `SELECT`, `FROM` und `LIMIT` abfragen

Jede Abfrage benötigt zwei Klauseln: `SELECT` sagt, was zurückgegeben werden soll, und `FROM` sagt, welche Entität gelesen werden soll. Mit eingehenden Anfragen beginnen:

```sql
SELECT timestamp, service, name, duration FROM Transaction
```

Dies ist eine **Ereignisabfrage**. Jede Zeile ist eine Anfrage. Ohne `LIMIT` erhalten Sie bis zu 100 Zeilen. Weniger verlangen:

```sql
SELECT timestamp, service, name, duration FROM Transaction LIMIT 10
```

Die Zeilen werden nach der ersten Spalte in absteigender Reihenfolge sortiert. Wenn Sie also `timestamp` zuerst einfügen, erhalten Sie die neuesten Anfragen am Anfang.

>[!NOTE]
>
> SQL hat keine `SELECT *`. Durch die Auflistung von Attributen werden Ergebnisse klein und lesbar gehalten. Das [Datenwörterbuch](#data-dictionary) und die automatische Vervollständigung im Editor zeigen, was verfügbar ist.

### Daten aggregieren

Die meisten Dashboards zeigen keine einzelnen Ereignisse an. Sie fassen sie zusammen. Ersetzen Sie die Attribute durch eine **Aggregatorfunktion**:

```sql
SELECT count(*) FROM Transaction
```

Das ist die Anzahl der eingehenden Anfragen im Fenster. Versuchen Sie es noch einmal:

```sql
SELECT average(duration) FROM Transaction
```

```sql
SELECT max(duration) FROM Transaction
```

```sql
SELECT uniqueCount(host) FROM Transaction
```

### Mehrere Aggregate gleichzeitig zurückgeben

Trennt Aggregate durch Kommas und benennt jedes mit `AS`:

```sql
SELECT count(*) AS requests, average(duration) AS avgMs, max(duration) AS maxMs FROM Transaction
```

>[!TIP]
>
> Aliase werden zu Spaltenüberschriften und Legendenbeschriftungen und werden in `ORDER BY` referenziert. Gewöhnen Sie sich an, jedes Aggregat zu benennen.

### Zeitfenster festlegen

Standardmäßig deckt eine Abfrage die **letzte Stunde** ab. Verwenden Sie `SINCE`, um weiter zurückzublicken:

```sql
SELECT count(*) AS requests FROM Transaction SINCE 1 day ago
```

Verwenden Sie `UNTIL`, um das Fenster in der Vergangenheit zu beenden. Dies zählt den gestrigen Traffic von vor 48 bis 24 Stunden:

```sql
SELECT count(*) AS requests FROM Transaction SINCE 2 days ago UNTIL 1 day ago
```

Einheiten können `second`, `minute`, `hour`, `day` oder `week` sein. Das Fenster kann höchstens 31 Tage betragen.

> **Wichtig**
>
> In **Erkunden** und in **Dashboards** steuert die **Zeitauswahl** oben auf der Seite das Fenster und überschreibt `SINCE`/`UNTIL`. Um einen anderen Punkt anzuzeigen, ändern Sie die Auswahl. Der Rest dieses Handbuchs lässt `SINCE` aus diesem Grund von Dashboard-Abfragen aus.

### Trends mit `TIMESERIES` darstellen

Fügen Sie `TIMESERIES` hinzu, um eine einzelne Zahl im Laufe der Zeit in eine Zeile umzuwandeln:

```sql
SELECT count(*) AS requests FROM Transaction TIMESERIES AUTO
```

`AUTO` wählt eine Bucket-Größe aus, damit das Diagramm etwa 120 Punkte hat (2 Minuten für ein 1-Stunden-Fenster, 15 Minuten für 24 Stunden). Sie können den Bucket auch explizit festlegen:

```sql
SELECT average(duration) AS avgMs FROM Transaction TIMESERIES 5 minutes
```

### Filtern mit `WHERE`

`WHERE` speichert nur die Zeilen, die Ihnen wichtig sind. Nur fehlgeschlagene Anfragen zählen:

```sql
SELECT count(*) AS errors FROM Transaction WHERE status = 'Error'
```

Bedingungen mit `AND`, `OR` und Klammern kombinieren:

```sql
SELECT count(*) AS slowOrFailed FROM Transaction WHERE service = 'checkout' AND (status = 'Error' OR duration > 2000)
```

`LIKE` mit `%` für Teilübereinstimmungen verwenden:

```sql
SELECT count(*) AS contentRequests FROM Transaction WHERE urlPath LIKE '/content/%'
```

>[!NOTE]
>
> Bei Zeichenfolgenwerten wird zwischen Groß- und Kleinschreibung unterschieden und einfache Anführungszeichen verwendet: `'Error'`, nicht `"Error"` oder `'error'`. `checkout` durch einen Dienst Ihres Mandanten ersetzen. Im nächsten Schritt erfahren Sie, wie Sie sie auflisten.

### Gruppieren mit `FACET`

`FACET` Gruppiert Ergebnisse, wie die `GROUP BY` von SQL. Listen Sie Ihre Services auf und geben Sie an, wie ausgelastet jeder ist:

```sql
SELECT count(*) AS requests FROM Transaction FACET service
```

Eine Facettenabfrage gibt standardmäßig die 10 wichtigsten Gruppen zurück. Verwenden Sie `LIMIT`, um mehr zu sehen:

```sql
SELECT count(*) AS requests, average(duration) AS avgMs FROM Transaction FACET service LIMIT 50
```

Kombinieren Sie `FACET` und `TIMESERIES`, um eine Zeile pro Gruppe zu erhalten:

```sql
SELECT count(*) AS requests FROM Transaction FACET service TIMESERIES AUTO LIMIT 5
```

Hier behält `LIMIT 5` die fünf meistbeschäftigten Serien bei.

### Speichern der Abfrage in einem Dashboard

1. Öffnen Sie **Dashboards → Erstellen eines Dashboards → Erstellen Sie ein benutzerdefiniertes Dashboard** und nennen Sie es _Mein erstes Dashboard_.
2. Klicken Sie auf **Widget hinzufügen**, wählen Sie **Einzelabfrage** aus und wechseln Sie zum Umschalter **SQL**.
3. Fügen Sie die Abfrage aus Schritt 6.7 ein und klicken Sie auf **Abfrage ausführen**.
4. Legen Sie **Titel** auf _Anfragen nach Service_ fest und wählen Sie den Diagrammtyp **Linie** aus.
5. Klicken Sie auf **Widget speichern** und dann in der oberen Leiste auf **Speichern**.

Sie haben Ihr erstes Dashboard erstellt.
