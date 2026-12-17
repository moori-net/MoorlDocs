# Prüfstand 2.7.0

Die folgende Matrix beschreibt die lokale Entwicklungsprüfung. Vor einer produktiven Freigabe bleiben ein autorisierter Vergleich mit Referenzauszügen pro Bankprofil und ein Einzug im Banktestsystem erforderlich.

| Fälle | Lokale Evidenz | Offene Prüfung |
| --- | --- | --- |
| A01, A02, A24, A29 | MariaDB 10.11, wiederholbare Basismigration, Shopware 6.7.16.2 mit Foundation 1.7.117, ZIP-Import, Aktivierungswechsel und Wiederinstallation mit zwei unveränderten Bindungen | Sicherung und Wiederherstellung im Zielbetrieb |
| A03–A08 | Offline-Schlüssel und Bankbrief, Prüfung der BTD-Profile, FinTS-SDK und Einmalablage, synthetische CAMT-Dokumente, BOOK, Wiederholung, defekte Seite, begrenzte ZIP-Extraktion und zwei Quellen am Wechseltag | Echte HKCAZ- und BTD-Daten, Bankberechtigungen, TAN, Paging und Sammler pro Bank |
| A09–A15, A21–A23 | Teilzahlungen und Soll-Snapshot in MariaDB, Shopware-Status und wiederholte Verarbeitung im Testshop, je ein Ereignis für Teilzahlung und Vollzahlung, Überschuss und zwei Teilausgänge, Rückgabe samt Gebühr trotz Ausschlussregel, mehrdeutige Kandidaten | Spezialformate, externe Änderungen und abweichende Flows im Zielshop |
| A16–A20 | Fristgrenze, Schutz, Bindungssperre, HTTP-Lesepfade und Fehler, Admin-Build, Chromium mit Kontodetail auf Deutsch und Englisch und 750 Pixel Fensterbreite, gesonderter PDO-Test | Rollenmatrix im Zielshop und Lasttest mit parallelen Workern |
| A25–A28, A30 | Einmalmandat, Limitgrenze, Neuplanung, XSD, simulierter Timeout nach genau einem Aufruf, Sperre unklarer Einreichungen, offene Gutschriften vor Ausführung und Bestätigung per Auszug | Keine Bankaufträge ausgeführt. Freigabeverfahren, Annahmeschluss und Bankantworten im Testsystem prüfen |

Die Konzeptdemo zeigt die geplanten Bedienabläufe. Die ausgelieferte Oberfläche verwendet Shopware und den Foundation-FormBuilder. Einstellungen und Änderungen erfolgen über eigene Befehle. Die derzeitige Checkout-Variante verwendet einmalige CORE-Mandate. Kontozugriff wird für alle Verkaufskanäle des jeweiligen Kontos gemeinsam vergeben. Eigene E-Mail-Vorlagen und ein automatischer Versand der Vorabinformation sind nicht eingerichtet.

## Paketprüfung

Die PHP-Suite umfasst 28 Tests, die Administration drei Node-Tests. Der ZIP-Import lief auf Shopware 6.7.16.2. Beide Tasks waren über den Shopware-Einzelaufruf ausführbar. Ein Testbenutzer ohne Bankrechte erhielt bei Statistik, fester Zuordnung und Lastschriftfreigabe HTTP 403. Ein ungültiges Konto lieferte HTTP 422, eine veraltete Revision HTTP 409. Chromium zeigte für vier gebuchte Eingänge 210,00 € in der deutschen Statistik. Bei einer Fensterbreite von 750 Pixeln blieb die Kontoansicht innerhalb der Fensterbreite.

In der isolierten Testinstallation durchlief die Transaktion TEST1048 mit 100 Euro Soll nach 40 und 70 Euro die Shopware-Zustände `paid_partially` und `paid`. Der Vorschlag über 10 Euro blieb nach Neuinstallation mit `--keep-user-data` erhalten. TEST1049 wurde mit 40 und 60 Euro bezahlt. Die erneute Verarbeitung beider Projektionsaufträge erzeugte keine erneuten Zahlungsereignisse.

Die synthetischen Bestellungen hatten beim ersten Statuslauf keine Kundenassoziation. Shopwares eigene Mail- und Download-Flows meldeten deshalb fehlende Daten. Das ist kein Nachweis für einen erfolgreichen Mailversand. Die lokale Prüfung hat keine echten Bankzugänge oder Überweisungen verwendet.

Die Hauptquelle wechselt konservativ zum nächsten Buchungstag in Kontolokalzeit. Umsätze der neuen Quelle vom Wechseltag bleiben als Vergleichsnachweise erhalten. Bei einem Wechsel den Stichtag im Banking kontrollieren. Für den Einzug über FinTS müssen die abgerufenen Bankparameter den Einzelauftrag HIDSES und das XML-Format `pain.008.001.08` enthalten.
