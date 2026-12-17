# Bankabgleich mit EBICS und FinTS 2.7.0

Diese Version setzt eine Neuinstallation voraus. Die frühere Datenstruktur und die Schlüssel früherer Versionen werden nicht übernommen. Ein Update von 0.x ist nicht vorgesehen. Vor dem Umstieg die bisherigen Geschäftsdaten separat sichern. 2.7.0 löscht die alten Daten nicht.

## Einrichtung

1. Shopware 6.7.15 oder höher innerhalb der unterstützten 6.7-Reihe und MoorlFoundation ab 1.7.117 verwenden. Administration und Storefront bauen, Worker und geplante Aufgaben betreiben. In der Plugin-Konfiguration den automatischen Abruf zunächst ausgeschaltet lassen.
2. Unter **Bestellungen → Bankabgleich → Bankkonten** den Kontoinhaber, die IBAN und die Währung eintragen. Für den Einzug zusätzlich BIC und Gläubiger-ID angeben. Benutzer-IDs geben Zugriff auf alle Zahlungswege des Kontos. Nur Benutzer mit Zuständigkeit für alle beteiligten Verkaufskanäle freischalten. Die Rolle Einrichtung hat Zugriff auf alle Konten. Rechte für Zuordnung, Bankdaten, Abruf und Einzugsfreigabe getrennt vergeben.
3. Unter **Zugänge** EBICS oder FinTS einrichten. Für zwei Protokolle am selben Konto zwei Zugänge verwenden. Die URL muss ein öffentlicher HTTPS-Bankendpunkt sein. Den Netzwerkzugriff des Workers und des Webservers auf die verwendeten Bankziele begrenzen.
   - EBICS 3.0 mit Host-, Partner- und Teilnehmer-ID anlegen. Über „Einrichten“ Schlüssel erzeugen, INI und HIA einzeln ausführen und den Bankbrief der Bank übergeben. Nach Freischaltung HPB abrufen, beide SHA-256-Zertifikatfingerabdrücke unabhängig mit den Bankangaben prüfen und Berechtigungen laden.
   - FinTS mit registrierter Produktkennung, BLZ, Benutzerkennung, PIN, TAN-Verfahren und gegebenenfalls TAN-Medium anlegen. Die Bank muss XML-Umsätze über HKCAZ bereitstellen. Die erste Kontoprüfung erfolgt beim Abruf.
4. Eine **Kontoquelle** mit Startdatum anlegen. Die erste Quelle wird Hauptquelle und aktiviert das Konto. Weitere Quellen liefern Vergleichsnachweise. Beim Wechsel der Hauptquelle den Wechseltag separat prüfen. Die neue Quelle bucht erst ab dem Folgetag. Den ersten Abruf auslösen und unter **Abrufe** Ergebnis und etwaige Freigabe prüfen. Bei App-Freigabe das TAN-Feld leer lassen. Ein Lauf umfasst höchstens 31 Tage. Den Verlauf bis heute nachholen. Bei vorübergehenden Transportfehlern ist ein erneuter Abruf nach einer Stunde möglich. Andere Fehler und abgelaufene Freigaben vor einem manuellen Neustart klären.
5. Unter **Zahlungswege** Verkaufskanal, Shopware-Zahlungsart und Kontowährung verbinden. Für Lastschriften eine eigene Zahlungsart mit passendem Standard-Handler verwenden. Den ersten erfolgreichen Abruf abwarten. Bei Lastschrift zusätzlich die Einzugsquelle auswählen.
6. Erst nach Abgleich der Testauszüge und Prüfung der Shopware-Flows den stündlichen Abruf aktivieren. Der Abruf-Task läuft alle fünf Minuten. Der Einzug läuft unabhängig davon alle zehn Minuten.

## Klärung und Auszahlung

Der Kontoauszug zeigt die gebuchten Umsätze. Ein eindeutiger Eingang über 40 Euro zu einer Transaktion von 100 Euro führt zu „teilweise bezahlt“. Weitere 70 Euro führen zu „bezahlt“ und einem Rückzahlungsvorschlag von 10 Euro. Manuelle Zuordnungen erfordern Vorschau, Begründung und abschließende Bestätigung. Sie sind endgültig. Umsätze können nicht gelöscht werden.

Eine gewünschte Kaufpreiserstattung am zugeordneten Eingang vorschlagen. **Jede Rückzahlung selbst im Banking ausführen.** Empfänger, Betrag und Referenz prüfen. Die angezeigte RP-Referenz exakt übernehmen. Ein Vermerk allein ändert den Saldo nicht. Der nächste eindeutig passende gebuchte Ausgang mit Empfänger-IBAN und Referenz verringert den offenen Betrag. Teilbeträge sind möglich. Eine reine Überschussrückzahlung verändert den Bezahlstatus nicht.

Unklare Zahlungen bleiben in den Klärfällen sichtbar. Eine kontobezogene IBAN-Regel erst nach Vorschau speichern. Die optionale Frist beginnt beim ersten Import, 0 deaktiviert sie. Manuell wieder geöffnete Einträge bleiben zur Prüfung gesperrt. Rücklastschriften und Verdachtsfälle separat prüfen. Die Klärung dokumentieren und bei fehlendem Original oder unbelegter Gebühr keine Ausgleichszahlung erfinden.

## SEPA-Einzug

Nur explizit freigeschaltete Einzugszugänge verwenden. Der Betrag muss unter dem Limit liegen, 0 erlaubt unbegrenzte Beträge. Im Checkout wird ein neues einmaliges CORE-Mandat erteilt. Unter **Lastschriften** exakten Betrag, Mandat und Fälligkeit prüfen, den Zahler vorab informieren und den Versandnachweis spätestens 14 Tage vor Fälligkeit erfassen. Das Plugin versendet diese Vorabinformation nicht selbst.

Der Einzugstask plant die automatische Einreichung drei Bankarbeitstage vor Fälligkeit zwischen 8 und 12 Uhr Kontolokalzeit. Die Bankfristen vorab prüfen. Eine Änderung des offenen Betrags vor Versand erfordert eine neue Vorabinformation. App- oder TAN-Freigaben nur nach Kontrolle des Auftrags bestätigen. Bei unklarer Antwort den Bankstatus klären. Der Auftrag bleibt gegen erneute Einreichung gesperrt. Erst die Auszugsgutschrift bestätigt die Zahlung.

## Betrieb

Das private Verzeichnis `var/moorl-ebics-private` außerhalb des öffentlichen Webverzeichnisses auf persistentem, zugriffsgeschütztem Speicher betreiben. Es muss für PHP und alle Worker gleich sein. Vor dem ersten Start bereitstellen und gemeinsam mit der Datenbank gesichert wiederherstellen können. Der Verlust der Schlüssel verhindert den Zugriff auf verschlüsselte Daten. Bei einer erneuten Aktivierung derselben Version die Daten beibehalten.
