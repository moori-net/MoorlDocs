# MoorlEbics 2.7.0 · Bankabgleich mit EBICS und FinTS

**Konzept für eine Neuinstallation · 17.12.2026** · Shopware 6.7 · MoorlEbics 2.7.0

**2.7.0 startet bei null.** Eine einzige [Basismigration](Datenmodell.md#migration-ab-270) im regulären Verzeichnis `src/Migration/` erstellt alle 20 Tabellen. Die sechs bisherigen Migrationsklassen entfallen. Es gibt keinen Updatepfad von 0.7.x, keine Abwärtskompatibilität und keinen Import früherer Plugin-Daten.

Die [Einrichtungsanleitung](../manual.tpl.md) beschreibt die implementierte Fassung. Der [Prüfstand vor der Bankabnahme](PRUEFSTAND.md) dokumentiert Testergebnisse und Einschränkungen.

[Admin-Entwurf mit Beispieldaten](Admin.html) · [Datenmodell und Migration](Datenmodell.md) · [Umsetzungsplan mit Abnahmetests](../superpowers/plans/2026-12-17-moorl-ebics-2.7.0.md) · [Dokumentation des Altstands](../../CODEX.md)

**Zum Ausprobieren** · `Admin.html` lokal im Browser öffnen. Bei L. Berger „Prüfen“ wählen, den Nachweis auswählen und zuordnen. In „Rückzahlungen“ den Vorschlag über 10 € ansehen und den nächsten Auszug simulieren. Unter „Zugänge“ lassen sich alle drei Protokollkonfigurationen und die ausstehende Bestätigung eines FinTS-Abrufs testen. Unter „Lastschriften“ einen geplanten Einzug bis zur Gutschrift durchspielen. Die Demo speichert nichts dauerhaft.

## 1. Was der Shopbetreiber künftig sieht

Beim Öffnen von **Bestellungen → Bankabgleich** stehen Rücklastschriften und ungeklärte Umsätze oben. Eine eindeutig bezahlte Bestellung verschwindet aus der Arbeitsliste. Im Kontoauszug und an der Bestellung bleibt jede Buchung mit Herkunft, Zeitpunkt und Begründung sichtbar. Für eine Rückzahlung erhält der Betreiber die Details zum Übertragen ins eigene Banking. Erst ein gebuchter Kontoausgang belegt die Ausführung.

**Durchgängiges Beispiel** · Bestelltransaktion T1 für Bestellung 10482, Soll 100,00 €.

| Ereignis | Feste Zuordnungen zu T1 | Shopware | Nächste Aktion |
|---|---|---|---|
| 40,00 € mit eindeutiger Referenz | +40 | Teilweise bezahlt | 60,00 € offen |
| Weitere 70,00 € | +40, +70 | Bezahlt | 10,00 € Rückzahlung vorgeschlagen |
| Betreiber überweist 10,00 € im Onlinebanking | unverändert | Bezahlt | Auf Bankbeleg warten |
| Nächster Abruf zeigt die Buchung nur vorgemerkt | unverändert | Bezahlt | Weiter warten |
| Gebuchte Belastung mit passender Rückzahlungsreferenz | +40, +70, −10 | Bezahlt | Ausgleich abgeschlossen |
| FinTS oder EBICS liefert denselben Umsatz erneut | unverändert | Bezahlt | Keine neue Buchung, keine zweite Benachrichtigung |

Die Überzahlung war nie Teil des Kaufpreises. Ihre Rückgabe darf keinen Shopware-Status „Erstattet“ und keine Erstattungsmail auslösen. Die Rückzahlung eines Kaufpreisanteils ist ein eigener Vorgang.

### Vorgaben und vorgeschlagene Produktentscheidungen

| Verbindliche Vorgabe | Ausgestaltung für 2.7.0 |
|---|---|
| EBICS und/oder FinTS | Pro Zugang ein Protokoll. Beliebig kombinierbare Zugänge, auch für dasselbe Konto. Eine führende Quelle je Konto, weitere Quellen zur Kontrolle und zum Wechsel. |
| SEPA-Lastschriften | **Der automatische SEPA-Lastschrifteinzug bleibt erhalten.** Das Plugin darf auf Basis eines gültigen Mandats den offenen Bestellbetrag zugunsten des Shopkontos einziehen. |
| Auszahlungen an Kunden | **Überweisungen und Rückerstattungen führt ausschließlich der Betreiber im eigenen Banking aus.** Das Plugin schlägt Beträge vor und gleicht gebuchte Ausgänge ab. Auch ein Statuswechsel, ein Flow oder eine Rücklastschrift darf keine Auszahlung auslösen. |
| Teilzahlungen und Überzahlungen | Mehrere Umsätze pro Shopware-Bestelltransaktion. Jeder einzelne Bankumsatz hat höchstens ein festes Ziel. Keine automatische Aufteilung einer Sammelüberweisung auf verschiedene Bestellungen. |
| Unveränderbare Zuordnung, keine manuelle Löschung | Feste Bindung auch für Admin, API, Massenaktionen und Wiederholungsimporte. Gegenbewegungen sind neue Umsätze. „Nicht relevant“ kann nur bei ungebundenen Umsätzen mit Begründung wieder geöffnet werden. |
| Fremdumsätze und Frist | Explizite IBAN-Liste und optionaler Fristablauf im Plugin. Vorgeschlagene Voreinstellung für die Frist ist aus, nach Aktivierung 30 Tage. Kritische Fälle bleiben sichtbar. |
| Neustart bei 2.7.0 | `MoorlEbics` und `moorl/ebics` bleiben die technischen Namen. Bankzugänge, Konten, Zahlungswege, Mandate und Regeln werden neu eingerichtet. Die Installation verändert keine vorhandenen Shopware-Bestellungen und startet keine Bankaufträge. |

## 2. Ergebnisse der Quellcodeprüfung

Die statische Prüfung bezieht sich auf 0.7.34 im Branch `6.7`, Commit `03a9b55`. Dieser Stand dient als fachliche Referenz. Die letzte Spalte beschreibt die geplante Änderung für die eigenständige Version 2.7.0.

| Stelle | Heutige Wirkung | Konsequenz für 2.7.0 |
|---|---|---|
| [MoorlEbics.php](../../src/MoorlEbics.php) ab Zeile 48 | `build()` hängt vom EBICS-Client ab. Die Deinstallation ohne Datenerhalt entfernt `config/ebics` vollständig. | Protokolle unabhängig registrieren. Keine pauschale Verzeichnislöschung. |
| [EbicsService](../../src/Core/Service/EbicsService.php) 169, 398–480 und [EbicsOrderService](../../src/Core/Service/EbicsOrderService.php) 74–150 | Konfiguration, Bankabruf, Lastschrift, Refund und Versand laufen zusammen. Downloadfehler können als leere Antwort mit fortgeschriebenem Zeitstempel enden. | Nur Leseoperationen im Abruf. Cursor je Datenquelle und Auszugsart erst nach vollständiger Verarbeitung. |
| [PaymentBooker](../../src/Core/Service/PaymentBooker.php) 54–154, 194–370 | Manuelle Unterzahlung scheitert, Zuweisung löscht den Ursprung. Automatik filtert auf Sollbetrag, nutzt Teilstrings, schreibt schon beim ersten Treffer und prüft Duplikate spät. | Zuerst Bankidentität sichern, danach alle Kandidaten prüfen. Ein gemeinsamer Buchungsdienst für manuelle und automatische Zuordnung. |
| Ebenda 249–359, 441–510, 626 ff. | Gleiche Richtung verhindert die übliche Rücklastschrift. Unbekannte Belastungen verschwinden. Erster offener Zahlungsversuch und Gesamtbetrag der Bestellung können falsch sein. Statusänderungen erzeugen Folgeaufträge. | Getrennte Prüfung von Rückgaben und Ausgängen. Tatsächlicher Zahlungsversuch und dessen Betrag. Keine Rückkopplung in Zahlungsaufträge. |
| [ParserExtension](../../src/Core/Parser/ParserExtension.php) 21–104 | Ein Datensatz je `Ntry`, verkettete Zwecke aller Details, Float, EUR-Fallback und kontounabhängige ID. Buchungsstatus und Rückgabeinformationen fehlen. | Einzelposten mit Abstimmung der Gesamtsumme, exakte Dezimalwerte, Herkunft, Buchungsstatus und Rückgabegrund. |
| [CheckoutSubscriber](../../src/Core/Checkout/CheckoutSubscriber.php), [TransactionSubscriber](../../src/Core/Content/Transaction/TransactionSubscriber.php) | Zwei Schreibrichtungen mit Context-Flags koppeln Shopware- und Plugin-Status. | Der Abgleich berechnet einen Zielstatus. Ein eigener Dienst prüft den Übergang. Fremde Statusänderungen werden als Abweichung sichtbar. |
| [Admin-Controller](../../src/Administration/Controller/EbicsController.php), [main.js](../../src/Resources/app/administration/src/main.js) und [Aktionsdialog](../../src/Resources/app/administration/src/module/moorl-ebics-transaction/component/action-modal/index.js) | Unter anderem Sync per GET, keine eigenen `_acl`-Vorgaben, Testbuchung im echten Abgleich, Delete, Bereinigung, Refund und editierbare Buchungsfelder. | Nur explizite Befehle mit serverseitigen Rechten, Vorschau und Versionsprüfung. Keine schreibbaren Bankdaten im FormBuilder. |
| [CartProcessor](../../src/Core/Cart/SepaMandateCartProcessor.php), [Storefront](../../src/Resources/views/plugin/moorl-ebics/banks.html.twig) | Mandatsablauf ungeprüft, unterschiedliche Auswahl über letzte Transaktion und erste passende Bank. | Dieselbe Kontoregel in Checkout, Bestellansicht und Matching. Mandatsstatus vor Nutzung prüfen. |
| Sechs Migrationen `1758565540` bis `1758565545` | `additionalCustomUpdate()` ist lokal auch in `MigrationStep` nicht definiert. Ein alter Fremdschlüssel löscht Buchungen mit der Währung. | Alle sechs Dateien aus dem 2.7.0-Paket entfernen. Die neue Basismigration schützt Belege vor kaskadierenden Löschungen. |

**Weiterverwenden** lassen sich die EBICS-Einrichtung, die BTD-Parameter, XSDs, der dreistündige Abruf, die Foundation-Registrierung, Bestell- und Kundenkarten, das Mandatsformular und die Flow-Benachrichtigungen. Den [Lastschrift-Builder](../../src/Core/Builder/GBIC/CustomerDirectDebitBuilder.php) und den SDD-Pfad aus [EbicsOrderService](../../src/Core/Service/EbicsOrderService.php) für den Einzug weiterentwickeln. Heute setzt der Builder pauschal `OOFF`, den aktuellen Tag und bei jeder Erzeugung neue IDs. Künftig bestimmt der gespeicherte Auftrag diese Werte. Der [Überweisungs-Builder](../../src/Core/Builder/GBIC/CustomerCreditTransferBuilder.php), die SCT-Registrierung in [builder.xml](../../src/Resources/config/builder.xml), das alte Freigabesystem für Auszahlungen und die gegenseitige Statussynchronisation entfallen.

## 3. Bankzugang, Abruf und SEPA-Lastschrifteinzug

```mermaid
flowchart LR
  EB[EBICS] --> I[Abruf je Konto und Quelle]
  FT[FinTS] --> I
  I --> D[Auszug und Originalpositionen]
  D --> B{Gebucht und eindeutig?}
  B -->|Ja| E[Bankumsatz]
  B -->|Nein| Q[Vormerkung oder Prüfung]
  SW[Shopware Bestelltransaktion] --> T[Zahlungsziel]
  T -->|Zahlungsart Lastschrift| L[Einzug mit gültigem Mandat]
  L -->|Ein Einzugszugang| P[EBICS oder FinTS]
  P -.->|Gebuchte Gutschrift| I
  E --> M[Abgleich]
  T --> M
  M --> A[Feste Zuordnung]
  M --> K[Klärfall oder nicht relevant]
  A --> S[Saldo und Shopware-Status]
  A --> V[Rückzahlungsvorschlag]
  V -.->|Hinweis| H[Betreiber überweist im eigenen Banking]
  H -.->|Späterer Kontoauszug| I
```

Ein **Zugang** hält die Verbindung zur Bank. Ein **Konto** identifiziert das Geldkonto über normalisierte IBAN und Währung. Die **Quelle** verbindet beide. Ein Zahlungsziel bildet genau eine versionierte `order_transaction` ab. Diese Trennung verhindert doppelte Bestellziele beim Wechsel des Bankprotokolls.

| Konstellation | Verhalten |
|---|---|
| Nur EBICS | Einrichtung mit Host, URL, Partner, Teilnehmer, Keyring und Bankbrief. Keine FinTS-Eingaben. |
| Nur FinTS | Einrichtung mit Bankkennung, URL, Benutzer/Kundenkennung, PIN-Verfahren, TAN-Medium und Kontowahl. Kein globaler Keyring-Dialog. |
| Beide, unterschiedliche Konten | Eigenständige Termine und Fehlerzustände. Eine offene TAN blockiert keinen EBICS-Abruf. |
| Beide, gleiche IBAN und Währung | Eine führende Quelle erzeugt Bankumsätze. Die Kontrollquelle ergänzt Nachweise. Bei fehlender Übereinstimmung zeigt das Dashboard die Differenz. Kontrollierte Übernahme mit Vorprüfung bei Ausfall oder Quellenwechsel. |

### EBICS

Für Version 3.0/GBIC die vorhandenen BTD-Profile `EOP/DE/camt.053/ZIP` und `STM/DE/camt.052/ZIP` bestätigen. Nur tatsächlich erlaubte Kombinationen aus den Bankberechtigungen benutzen. Fehlende Berechtigung als Befund melden. INI/HIA, Brief, HPB mit Abgleich der Bankschlüssel und HKD sind getrennte Schritte der Einrichtung. Nur Schlüssel des explizit eingerichteten Zugangs verwenden. Keine automatische Suche in früheren Plugin-Verzeichnissen und keine Neuinitialisierung im Hintergrund. Testen und Abrufen dürfen kein INI/HIA auslösen. Auftragsbezogene Rückmeldungen aus PTK/HAC, soweit verfügbar, zur Klärung von Einreichungen auswerten. Nur der gebuchte Umsatz zählt als Zahlung. Die Datenformate orientieren sich an [Anlage 3 der Deutschen Kreditwirtschaft](https://www.ebics.de/de/datenformate) und den [Beispielen für Kontoinformationen](https://www.ebics.de/de/datenformate/ergaenzende-dokumente).

### FinTS

Für FinTS 3.0 PIN/TAN ist [nemiah/php-fints 4.2.0](https://packagist.org/packages/nemiah/php-fints) ein zu testender Kandidat. Vor Auslieferung die [Produktregistrierung der Deutschen Kreditwirtschaft](https://www.fints.org/de/hersteller/produktregistrierung) für das Produkt sicherstellen, Kennung und Version beim Dialogstart senden. Keine fremde Produktkennung oder mitgelieferte [DK-Bankenliste](https://www.fints.org/de/hersteller/bankenliste).

- Bank- und Benutzerparameter auslesen, Konten auswählen, unterstützte Geschäftsvorfälle und Formate anzeigen. Bevorzugt HKCAZ über [GetStatementOfAccountXML](https://github.com/nemiah/phpFinTS/blob/master/src/Action/GetStatementOfAccountXML.php). Zuerst camt.052/053.001.08 unterstützen. Abweichende Versionen und HKKAZ/MT940 nur über separat getestete Parserprofile. Inkompatible Banken vor Aktivierung benennen. Keine universelle Bankkompatibilität voraussetzen.
- Bank kann beim Anmelden oder Lesen eine [TAN bzw. App-Bestätigung](https://github.com/nemiah/phpFinTS/blob/master/Samples/login.php) fordern. Abruf auf `waiting_auth` setzen. Temporären Dialog verschlüsselt, einmalig, an Zugang, Lauf und berechtigte Sitzung gebunden fortsetzen. Scheduler erzeugt keine TAN-Schleife. Admin zeigt Bank, Konto, Zweck „Umsätze abrufen“, Ablauf und „Abruf bestätigen“. Bei App-Freigabe Bankintervalle und Versuchslimit achten. Abbruch, falsche PIN und Timeout stoppen den Lauf ohne Cursorfortschritt.
- Keine dauerhafte TAN-Speicherung. Unbeaufsichtigter PIN-Abruf nur mit eigens eingerichteter sicherer Ablage. Ohne diese Ablage interaktiv anmelden. Auch mit Ablage kann die Bank Interaktion verlangen.

### SEPA-Lastschrifteinzug

**Einzug und Auszahlung sind getrennte Prozesse.** Der einzige zulässige Zahlungsauftrag belastet das im Mandat benannte Kundenkonto und schreibt dem hinterlegten Shopkonto gut. Der Dienst akzeptiert eine Einzugs-ID. Nutzer und Flows können weder Empfänger noch XML, Auftragsart oder einen frei gewählten Betrag übergeben. Abruf, Verbindungstest und Rückzahlungsabgleich haben keinen Zugriff auf die Einreichung.

| Zugang | Einzug |
|---|---|
| EBICS | Bestehenden BTU-Pfad für SDD mit `pain.008` erhalten. Nur die für Konto und Teilnehmer freigeschaltete Profilkombination nutzen, etwa `COR` für CORE oder `B2B` für Firmenlastschriften. `SCT` und `pain.001` sind ausgeschlossen. Grundlage sind die [DK-Datenformate](https://www.ebics.de/de/datenformate). |
| FinTS | Einzug bei nachgewiesener Unterstützung des konkreten Geschäftsvorfalls, Mandatstyps und XML-Formats durch Bank und Adapter anbieten. Das [phpFinTS-Beispiel für Basislastschriften](https://github.com/nemiah/phpFinTS/blob/master/Samples/directDebit_phpSepaXml.php) ist Ausgangspunkt für die Prüfung. Keine pauschale B2B-Zusage. Eine erforderliche TAN oder App-Freigabe zeigt ausdrücklich „Lastschrift einreichen“ mit Betrag, Mandat und Fälligkeit. |
| Beide | Pro Zahlungsweg genau **einen** Einzugszugang desselben Shopkontos wählen. Beispielsweise Einzug via EBICS, Abruf via FinTS. Keine doppelte Einreichung und kein automatischer Wechsel bei Verbindungsfehlern. Ein reiner Lesezugang bleibt für Vorkasse, Rechnung und den Abgleich verfügbar. |

1. **Bestellung.** Bei Zahlungsart Lastschrift Gläubiger-ID, EUR-Konto, Mandat, Typ, Nutzungsart, Limit und Einzugsberechtigung prüfen. Für den konkreten Zahlungsversuch einen Auftrag planen. Einmalmandat nur einmal verwenden, bei wiederkehrenden Mandaten die passende Sequenz aus der belegten Nutzung bestimmen. Kein Einzug aus Vorkasse, Rechnung oder bloßem Shopware-Statuswechsel.
2. **Termin.** Fälligkeit aus Bankarbeitstagen, Annahmeschluss, Einreichungsfrist und vereinbarter Vorabinformation bestimmen. Exakten Betrag und Fälligkeit z. B. in der Bestellbestätigung mitteilen und die Mitteilung dokumentieren. Ohne abweichende Vereinbarung mindestens 14 Kalendertage Vorlauf für die Vorabinformation einplanen. [Deutsche Bundesbank zur Vorabinformation](https://www.bundesbank.de/action/de/613964/bbksearch?pageNumString=1)
3. **Automatischer Einzug.** Ein eigener geplanter Task reicht fällige Aufträge ein. Unmittelbar vorher aktuellen Zahlungsversuch, Mandat, Storno, Saldo, offene Abgleichkonflikte und Einreichungsfenster erneut prüfen. Bei Vollzahlung vor Versand entfällt der Einzug. Sind von angekündigten 100 € bereits 40 € gebucht, den alten Plan stoppen und nur 60 € mit aktualisierter Vorabinformation und passendem Termin einplanen. Nach Einreichung bei zusätzlicher Zahlung keinen weiteren Auftrag erzeugen. Einen belegten Überschuss wie gewohnt zur manuellen Rückzahlung vorschlagen.
4. **Bankantwort.** Nachrichten-, Zahlungs- und End-to-End-ID vor dem ersten Sendeversuch festschreiben. Bei verlangter Bankfreigabe denselben Vorgang fortsetzen. Bei unklarer Übermittlung, abgebrochenem Dialog mit unbekanntem Ergebnis oder ausbleibender Gutschrift den Fall im Dashboard klären. Keine automatische Neueinreichung. Eine eindeutige Ablehnung getrennt ausweisen.
5. **Verbuchung.** Weder Upload noch Annahme durch die Bank setzen „Bezahlt“. Die gebuchte Gutschrift über End-to-End-ID, Konto, Betrag und Mandatsdaten mit dem Auftrag und seinem Zahlungsziel abgleichen. Eine abweichende Summe erfordert Prüfung. Ein bereits eingezogener Betrag kann später als Rücklastschrift zurückkommen. Dann den Originaleingang erhalten, den Rücklauf verbuchen und einen Klärfall eröffnen. Kein automatischer erneuter Einzug.

### Gemeinsamer Import

1. Geplanter Abruf und „Jetzt abrufen“ verwenden dieselbe Warteschlange. Zugang für den Bankdialog serialisieren. Keine SQL-Transaktion während Netzwartezeit. Pro Quelle und Auszugsart ein Fortschritt, initiales Datum ausdrücklich wählen. Standardvorschlag drei Tage Überlappung, Nachabruf mit frei wählbarem Zeitraum ohne Rücksetzen des regulären Fortschritts.
2. Alle Seiten, Konten im Dokument und Formate prüfen. Original mit Prüfsumme geschützt ablegen. Unbekanntes Eigenkonto isolieren. Auszugsfolge und Salden, soweit vorhanden, prüfen. Bankfehler, unvollständiges Dokument und erfolgreicher Leerabruf sind verschiedene Ergebnisse.
3. Je `Ntry` die `TxDtls` getrennt auslesen. Einzelbeträge einschließlich belegter Gebühren müssen die Buchung erklären. Niemals Kopf und Details parallel zählen. Ungelöster Sammler ohne belastbare Einzelposten geht in die Klärung. Keine Verteilung durch Schätzung.
4. Nur sicher gebuchte Umsätze, z. B. `Sts/Cd = BOOK`, dürfen verbucht werden. Vorgemerkte Positionen bleiben sichtbar. Eine später gebuchte Version verknüpfen. Das Dateiformat allein entscheidet nicht, da auch ein FinTS-Umsatzbericht gebuchte Positionen liefern kann.
5. Wiederholte Positionen und kontenbezogene Bankreferenzen **vor** der Zuordnung prüfen. Ein gleicher Betrag am gleichen Tag allein erklärt keine Dublette. Verfahren und Transaktionsgrenzen im [Datenmodell](Datenmodell.md).
6. Erst nach vollständiger, dauerhafter Speicherung aller Positionen samt Arbeitsaufträgen oder Klärfällen den Cursor fortschreiben. Technische Fehler zurückstellen und mit Wartezeit wiederholen. Keine stillen Lücken. Ein fachlich ungeklärter Umsatz blockiert keine späteren Auszüge.

## 4. Zuordnung und Zahlungsstatus

### Ein Zahlungsziel pro Zahlungsversuch

Der Betreiber wählt für jede Kombination aus Verkaufskanal, Zahlungsart und Währung exakt ein Konto und die Art Vorkasse, Rechnung oder SEPA-Lastschrift mit festem Einzugszugang. Doppelte aktive Regeln verhindern das Speichern. Bei fehlender Regel keine Bankdaten einer zufälligen Bank zeigen. Abweichungen für konfigurierte Zahlungsarten im Dashboard melden.

Nach dem Checkout und bei neu angelegten Zahlungsversuchen die Live-Version der konkreten Transaktion laden. Maßgeblich sind `order_transaction.id`, `version_id`, `getAmount()->getTotalPrice()` und die Bestellwährung. Bei mehreren Versuchen die aktuelle primäre Transaktion prüfen. Historische Ziele behalten ihre Zuordnungen. Ersetzte und stornierte Versuche für Automatik sperren. Änderungen am Soll mit bereits gebuchten Zahlungen als Konflikt prüfen. Ein Nachlauf findet verpasste Ziele aus Admin-Anlage und Zahlungsartwechseln.

Für neue Ziele eine eindeutige kopierbare Referenz wie `Z-10482-K7M4` auf Bestellabschluss, Bestellseite und in Zahlungsinformationen ausgeben. Bestellnummern als begrenzte, vollständige Tokens erkennen. Alphanumerische Grenzen, Großschreibung, Leerzeichen und führende Nullen testen. `1048` trifft nicht `10482`. Mehrere Zahlungsversuche mit derselben Bestellnummer verhindern die automatische Zuordnung über die Nummer allein.

### Entscheidungsreihenfolge

Zuerst alle strukturierten Zahlungsreferenzen und die vollständigen erkannten Bestellnummern im Verwendungszweck prüfen. Beim Abgleich gilt die gespeicherte Zuordnung des Zahlungsziels zum Eigenkonto. Die aktuelle Kontokonfiguration darf frühere Bestellungen nicht umleiten. Enthält eine Buchung mehrere widersprüchliche Referenzen, geht sie auch bei einem exakten Einzelvergleich zur Prüfung. Fehlt bei der Eingangsbuchung die Gegen-IBAN, kann eine eindeutige Zahlungsreferenz trotzdem für den Eingang genügen. Für eine nachfolgende Rückzahlung ist der Empfänger separat zu klären.

| Rang | Prüfung | Ergebnis |
|---|---|---|
| 1 | Bereits zugeordnet, Vormerkung, ungeklärte Identität, Währungs- oder Kontokonflikt | Bestehende Bindung unverändert lassen. Unsichere Daten separat prüfen. |
| 2 | Strukturierte Rückgabe, Storno oder Indiz einer Rücklastschrift | Sonderprüfung vor allen Rückzahlungs- und Ausschlussregeln, auch bei passender IBAN. |
| 3 | Gebuchte Belastung | Offene Rückzahlung prüfen. Sonstige Ausgänge als ungeklärt zeigen, manuell klassifizierbar. |
| 4 | Gebuchte Gutschrift | Bei Lastschrift zuerst Einzugsreferenz und Mandatsbezug prüfen. Konflikte sperren den allgemeinen Abgleich. Alle Referenzen und zulässigen Ziele im Konto und in der Währung ermitteln. Ein eindeutiger, widerspruchsfreier Treffer erlaubt feste Zuordnung auch bei abweichendem Betrag. |
| 5 | Mehrere Treffer, widersprüchliche Hinweise, inaktives Ziel, unerwartete zweite Zahlung auf bezahltes Ziel | „Prüfen“ mit Begründung und Kandidaten. Betrag, Name oder IBAN allein reichen nie. Bei bestätigter Doppelzahlung ganzen Überschuss vorschlagen. |
| 6 | Kein plausibles Ziel, kein Schutzgrund | IBAN-Regeln prüfen. Sonst „Nicht zugeordnet“ mit manueller Suche, optionalem Ablaufdatum und erneuter Prüfung beim Entstehen eines passenden Ziels. |

Manuell sieht der Betreiber alle zulässigen Versuche, den bereits gezahlten Betrag und die Auswirkung vor dem Bestätigen. Der Server prüft Konto, Währung, Richtung, Status, Rechte, Betrag und offenen Rest unter Sperre erneut. Manuelle Begründung bei fehlender Referenz oder Mehrdeutigkeit verlangen. Veraltete Vorschau mit HTTP 409 ablehnen. Erst „Verbindlich zuordnen“ schreibt die Zuordnung. Kein Umhängen, Entfernen oder manuelles Überschreiben des Betrags. Bei einer Fehlzuordnung bleibt ein dokumentierter Klärfall mit externer Korrektur. Keine verdeckte Gegenbuchung ohne Bankbeleg.

### Rechenregeln

Beträge als ganze kleinste Währungseinheiten führen. Dezimalstellen je Währung festhalten. Externe Dezimalwerte exakt interpretieren, Shopware-Preis einmal an der Systemgrenze nach der Bestellrundung umwandeln. Unbekannte Währung, nicht darstellbare Präzision, Null oder Überlauf verlangen Prüfung. Keine Betrags- oder Wechselkurstoleranz.

| Größe | Berechnung je Zahlungsziel |
|---|---|
| S | Soll der Bestelltransaktion |
| E | Summe aller fest zugeordneten Eingänge |
| L | Summe belegter Rücklastschrift-Hauptbeträge, Gebühren separat |
| U | Summe belegter Rückgaben von Überzahlungen |
| W | Summe belegter Kaufpreiserstattungen |
| Deckung D | E − L − U |
| Noch zu zahlen | max(0, S − D) bei laufender Forderung |
| Offener Überschuss | max(0, D − S) |
| Neuer Vorschlag | Offener Überschuss abzüglich noch nicht ausgeglichener Überschussvorschläge, mindestens null |
| Netto beim Shop | D − W, vor separat ausgewiesenen Gebühren |

Gewollte Kaufpreiserstattung W öffnet keine neue Forderung. Sobald W positiv ist, die Restforderung aus dem normalen Mahnablauf nehmen und den Erstattungskontext anzeigen. Unplausible Salden, überholte Vorschläge nach Rückgabe und kombinierte Erstattungs-/Rücklastschriftfälle zur Prüfung sperren. Vorschläge selbst verändern keine Summe.

| Lage | Shopware-Ziel | Aktion über `OrderTransactionStateHandler` |
|---|---|---|
| Noch kein Geldeingang | bisheriger zulässiger Ausgangsstatus | keine künstliche Autorisierung |
| 0 < D < S | `paid_partially` · Teilweise bezahlt | `paidPartially()` |
| D ≥ S | `paid` · Bezahlt | `paid()` |
| Reiner Ausgleich des Überschusses | `paid` bleibt erhalten | keine erneute Transition |
| Bestätigte Warenrückzahlung 0 < W < min(S, D) | `refunded_partially` | `refundPartially()` |
| Vollständige Rückgabe des vereinnahmten Kaufpreisanteils W = min(S, D) > 0 | `refunded` | `refund()` |
| Eindeutige gebuchte Rücklastschrift | `chargeback` und sichtbarer Klärfall | `chargeback()`, Vorrang vor normaler Deckung |

Keine Wiederholung desselben Status. Bei späterer Nachzahlung nach Rücklastschrift erst die Klärung abschließen, dann aktuellen Saldo projizieren. Nur erlaubte Übergänge der installierten State Machine nutzen. Vorher `StateMachineRegistry::getAvailableTransitions('order_transaction', id, 'stateId', context)` lesen. Keine direkten `state_id`-Updates und keine künstlichen Zwischenzustände. Bei fremder Änderung oder blockierter Transition den Beleg behalten und „Shopware-Status prüfen“ anlegen. Den Auftrags- und Lieferstatus lässt das Plugin unberührt. Siehe [Shopware-Zahlungsstatus](https://docs.shopware.com/de/shopware-6/konfiguration/bestellungen/uebersicht/) und [Flow-Ereignisse](https://docs.shopware.com/de/shopware-6/konfiguration/einstellungen/shop/flow-builder/).


## 5. Rückzahlungen, Rücklastschriften und Fremdumsätze

### Rückzahlung durch den Betreiber

1. Bei Überzahlung automatisch einen Vorschlag für den zusätzlichen Überschuss mit Bezug auf die verursachende Zahlung erstellen. Bei einer Retoure kann der Betreiber die erwartete Kaufpreiserstattung mit Betrag, Grund und Originalzahlung erfassen. Obergrenze ist der noch nicht erstattete, belegte Kaufpreisanteil abzüglich offener Reservierungen. Keine automatische Ableitung des Betrags aus einem Shopware-Status.
2. Anzeige von Herkunft, Betrag, Währung, ursprünglichem Absender, Zielkonto und einmaliger Referenz wie `R-10482-X6F9`. Bei mehreren Zahlern, widersprüchlicher oder fehlender IBAN erst Empfänger prüfen. Kein ungeprüftes Übernehmen einer IBAN aus dem Verwendungszweck. Für Auszahlungen gibt es weder Überweisungsauftrag noch Freigabe, SEPA-Datei oder Weiterleitung ans Banking. Text im Admin „Bitte im eigenen Banking überweisen. Die Buchung wird mit dem Kontoauszug abgeglichen.“
3. Der Vorschlag ist sofort abgleichbar. „Im Banking veranlasst“ ist eine optionale Notiz mit Zeitstempel. Sie verhindert versehentliche Wiederholung und hat keine finanzielle Wirkung. Ein nicht mehr zutreffender Vorschlag wird begründet zur Prüfung gestellt. Bereits belegte Teilbeträge bleiben fest.
4. Bei jedem Abruf und bei nachträglicher Erfassung gegen bereits offene Ausgänge prüfen. Automatisch nur bei gebuchter Belastung, gleichem Eigenkonto, Währung, eindeutiger exakter Rückzahlungsreferenz, bestätigter Gegen-IBAN und Betrag gleich offenem Rest. Keine Rückgabeindikatoren. Bei eindeutiger Referenz und kleinerem Betrag mit denselben übrigen Nachweisen Teilausgleich, Rest weiter offen. Keine Zuordnung nur nach Betrag oder zeitlicher Nähe.
5. Die Gegenbuchung erhält dasselbe Zahlungsziel und die ID des Vorschlags. Fehlende oder gekürzte Referenz, zu hoher Ausgang, abweichender Empfänger, mehrere passende Ausgänge oder Sammelüberweisung erzeugen eine Prüfung. Berechtigte können einen belegten Ausgang mit Begründung verbinden, sofern der Betrag den Rest deckt oder darunterliegt und die harten Kontoprüfungen bestehen. Kein „erledigt“ ohne Beleg. Bleibt die Belastung aus, bleibt der Vorgang offen. Wiedervorlage nach vorgeschlagenen sieben Tagen, niemals automatischer Neuversand.

### Rücklastschrift

- Die [EPC-Hinweise zu SEPA-Lastschriftrückgaben](https://www.europeanpaymentscouncil.eu/document-library/guidance-documents/guidance-reason-codes-sepa-direct-debit-r-transactions) unterscheiden mehrere Arten von Ausnahmen. Je Bankprofil `BkTxCd`, `RtrInf` mit Grund und Originalgeschäft, `RvslInd`, ursprüngliche End-to-End-ID, Mandat, Gläubiger, Betrag und Richtung auswerten. Ein Stichwort, ein Rückgabegrund oder eine Belastung allein beweist keine Rücklastschrift.
- Strukturierter Lastschriftrücklauf plus eindeutige Referenz zur ursprünglichen fest gebuchten Lastschrift und passender Hauptbetrag ergeben eine feste Gegenbuchung. Die Zuordnung wird an den **ursprünglichen Eingang** geknüpft, auch wenn dieser bereits „bezahlt“ ist. Gegenläufige Richtung ist erwartet. Die ursprüngliche Zuordnung bleibt bestehen.
- Bei 103 € Belastung für 100 € Einzug und nachweislich 3 € Gebühr gehen 100 € in L ein. Ohne belegte Zerlegung ist eine Prüfung erforderlich. Fehlender Eingang, mehrdeutiges Mandat, ungebuchte Ablehnung oder Freitextverdacht führen ebenfalls zur Prüfung ohne automatische Statusänderung. Bei später eintreffendem Original erneut prüfen.
- Bestätigte Fälle **und Verdachtsfälle** sichtbar priorisieren, auch nach sicherer Zuordnung. Anzeige von Grundcode, Beleg, Gebühren, Zahlungsziel, Mandat, Zuständigkeit und nächstem Schritt. Nur mit Ergebnis und Bearbeiter schließen. Keine automatische Mandatssperre, Mahnung, Erstattung oder erneute Einziehung.

### Nicht relevante Buchungen

- Unter **Erweiterungen → MoorlEbics → Konfiguration** eine Liste für Absender-IBANs anbieten. Optional auf eigenes Konto begrenzen. Leerzeichen entfernen, Großschreibung, Länderformat und Prüfsumme validieren, Duplikate zurückweisen. Exakter Abgleich mit der strukturierten Gegen-IBAN. Regeln über eine eigene Konfigurationskomponente mit maskierter Anzeige und geschütztem Speicher verwalten.
- Beispiel „Interner Geldtransfer“ trifft nur unzugeordnete Eingänge ohne plausible Bestellreferenz. Dieselbe IBAN mit passender Zahlungsreferenz wird regulär zugeordnet. Regeländerung wirkt ab Aktivierung. Rückwirkende Anwendung erfordert Vorschau mit Anzahl und Summe je Währung sowie ausdrückliche Bestätigung.
- „Nicht relevant“ mit Grund jederzeit für ungeklärte, ungebundene normale Zahlungen. Täglicher Fristlauf ab erstmaligem vollständigem Import, unabhängig vom historischen Buchungsdatum. Bei aktivierter Frist gilt `first_seen_at + N × 24 h` in UTC, fällig ab Gleichheit. N = 0 deaktiviert die Automatik. Vor Ausführung Kandidaten, Regelversion und Bindung erneut prüfen.
- Schutz bei Rücklastschrift, Rückzahlungsbezug, Mehrdeutigkeit, Identitätskonflikt, laufender Klärung, fehlendem Auszug oder Statuskonflikt. Keine automatische Ausblendung solcher Fälle. „Nicht relevant“ ist ein Listenfilter mit Grund, Regelversion und Historie. Eine begründete Wiederöffnung setzt die automatische Einstufung bis zur manuellen Entscheidung aus. Kein Löschpfad.
- Schließt die Bank erst später einen fehlenden Auszug oder trifft ein Zahlungsziel verspätet ein, auch bisher automatisch ausgeblendete Positionen auf neue eindeutige Hinweise prüfen. Einen Treffer als Klärfall hervorheben. Eine rein manuelle Einstufung oder feste Bindung bleibt unangetastet.


## 6. Administration mit MoorlFoundation

Der [klickbare Entwurf](Admin.html) zeigt den täglichen Arbeitsablauf mit lokalen Beispieldaten. Er ist eine eigenständige Ansicht zur Besprechung. Im Plugin übernehmen Foundation und Shopware Navigation, Formulare, Komponenten, Stil und Rechte.

### Einstieg und Arbeitsabläufe

| Ansicht | Inhalt und Aktionen |
|---|---|
| **Bankabgleich → Dashboard** | Alle zulässigen Konten, Zeit und Ergebnis des letzten vollständigen Abrufs je Quelle, fehlende Freigaben. Anklickbare Zähler für Rücklastschriften, nicht zugeordnete Eingänge, offene Rückzahlungen und Teilzahlungen. Offene kritische Fälle bleiben unabhängig vom Zeitraum sichtbar. |
| **Klärung** | Rücklastschrift oder Verdacht zuerst, danach technische Konflikte, nicht zugeordnete Ein- und Ausgänge und fällige Wiedervorlagen. Nach Alter sortiert. Filter für Konto, Verkaufskanal soweit zuordenbar, Betrag, Zeitraum, Grund, Zuständigkeit und Status. Suchbegriff, Seite und Filter bleiben beim Zurückkehren erhalten. |
| **Umsätze** | Unveränderbare Liste mit Buchungs-/Wertstellungstag, Vorzeichen, Betrag, ISO-Code, Gegenpartei, Referenz, Herkunft und Ergebnis. Filter „Nicht relevant“ und „Vorgemerkt“. Detail zeigt Originalnachweise, Zuordnung und Verlauf. Keine Bearbeitung von Bankfeldern, keine Auswahl zum Löschen. |
| **Lastschriften** | Geplante und eingereichte Einzüge mit Bestellung, Mandat, Betrag, Fälligkeit, Einzugszugang, Bankfreigabe und Beleg. Fehlende Freigaben, Ablehnungen und ungeklärte Übermittlungen auch im Dashboard hervorheben. Kein Wiederholen bei unklarem Ausgang. |
| **Rückzahlungen** | Vorschläge, vom Betreiber vermerkte Überweisungen, bereits ausgeglichene Teilbeträge, Rest und Beleg. Maskierte Bankverbindung, separat berechtigtes Anzeigen und Kopieren. Keine Schaltfläche „Ausführen“. |
| **Statistik** | Zeitraum, Konto und Währung. Gebuchte Eingänge, offene Beträge, Überzahlungen, Rückzahlungen nach Art und Rücklastschriften separat. Klick auf eine Zahl öffnet die zugrunde liegenden Umsätze. |
| **Einstellungen → Zugänge und Konten** | Erst Protokoll wählen, Verbindung einrichten, Konten auswählen, Zahlungswege festlegen, ersten Zeitraum vorschauen, Aktivierung. Unterstützte Formate und letzte Fehler pro Quelle. Keine Schlüsselpflicht für FinTS. |
| **Bestellung / Kunde** | Pro Zahlungsversuch eine Karte mit Soll, Eingang, offen, Überschuss, Rückgaben, letztem Statuswechsel und Link zum Beleg. Kundenkarte für Mandate mit Status und Historie. Kein paralleler Zuordnungsdienst in der Karte. |

**Klärungsdialog** · Links stehen Kontoauszug, maskierter Absender, Datum und Zweck. Rechts liefert die Suche Bestellnummer, Zahlungsversuch, Zahlungsart, Kunde, Referenztreffer und offenen Betrag. Die Vorschau zeigt „Bisher 40 €, Eingang 70 €, danach 110 € von 100 €, Rückzahlungsvorschlag 10 €“. Ohne Auswahl keine Hauptaktion. Vor Abschluss den Hinweis „Diese Zuordnung ist endgültig“ und das konkrete Ziel erneut anzeigen. Für Rückgaben den Originalbeleg statt einer allgemeinen Bestellsuche anbieten.

**Betriebszustände** · Leeres Konto mit Einrichtungsaktion, korrekt leerer Filter, wartender Abruf, fehlende Rechte, abgelaufene TAN, veraltete Daten mit Zeitstempel und wiederholbarer Fehler sind eigene Ansichten. Zustände zusätzlich zu Farben mit Text auszeichnen. Tastaturbedienung, Fokusführung im Dialog, Vorzeichen, lokalisierte Beträge und DE/EN-Snippets in die Abnahme aufnehmen.

### Technische Einbindung

Der lokale Foundation-Commit `1a3ea699` liefert `customTabs` in Version **1.7.117**. Ziel im Manifest `moorl/foundation: ~1.7.117` und passend dazu `shopware/core: ~6.7.15`. Lokal meldet `vendor/composer/installed.json` Core 6.7.15.1, die Root-Lockdatei dagegen 6.7.0.0-rc2. Gegen eine reproduzierbare Installation prüfen. Der Altstand `~1.7.29` garantiert die Tabs nicht.

- Wie in `main.js` erst bei `MoorlFoundationReady` registrieren. Die bestehenden Helper [ModuleHelper](../../../MoorlFoundation/src/Resources/app/administration/src/core/helper/module.helper.js), [FormBuilderHelper](../../../MoorlFoundation/src/Resources/app/administration/src/core/helper/form-builder.helper.js) und [Detailseite](../../../MoorlFoundation/src/Resources/app/administration/src/component/page/detail/index.js) verwenden. Als reales Muster dient das [Sale-Modul des TicketVendor](../../../MoorlTicketVendor/src/Resources/app/administration/src/module/moorl-tv-sale/index.js).
- `customTabs` erweitert das **Entitätsdetail**. Für den kontoübergreifenden Einstieg eine eigene Shopware-Seite unter `sw-order` registrieren. Dashboard, Klärung und Statistik als dieselben Komponenten mit optionalem `accountId` wiederverwenden. Keine künstliche globale Konto-Entität.
- Konten und Zugänge über `ModuleHelper.registerModule`, `properties` und `entityMapping` konfigurieren. Sensible Felder aus den öffentlichen Entity-Definitionen heraushalten. Die Buchungshistorie wird über eine Lese-API mit paginierten Tabellen geladen. Kein generischer CRUD-Zugriff auf Geldbewegungen.

```js
MoorlFoundation.ModuleHelper.registerModule({
    entity: 'moorl_ebics_account',
    name: 'moorl-ebics-account',
    pluginName: 'MoorlEbics',
    componentConfig: {
        list: { allowInlineEdit: false, allowDelete: false },
        detail: { allowDelete: false }
    },
    entityMapping: {
        name: { tab: 'general', card: 'account', order: 10 },
        active: { tab: 'general', card: 'account', order: 20 },
        currencyCode: { tab: 'general', card: 'account', order: 30 }
    },
    customTabs: [
        { name: 'dashboard', componentName: 'moorl-ebics-dashboard',
          position: 0, allowCreate: false, privilege: 'moorl_ebics_account:dashboard' },
        { name: 'review', componentName: 'moorl-ebics-review',
          position: 1, allowCreate: false, privilege: 'moorl_ebics_account:review' },
        { name: 'statistics', componentName: 'moorl-ebics-statistics',
          position: 2, allowCreate: false, privilege: 'moorl_ebics_account:statistics' }
    ]
})
```

Die Detailkomponenten erhalten `item` und `entity`. Im Kontodetail aus `item.id` filtern. Neue Konten beginnen mit dem ersten bearbeitbaren Tab, bei bestehenden Konten steht das Dashboard an Position 0, soweit berechtigt. Labels unter `moorl-ebics-account.tab.*` testen. Bei ungespeicherten Änderungen warnen. Schaltflächen für Kontoidentität, Zugangsdaten und Aktivierung verwenden eigene validierende Endpunkte.

**Kennzahlen** · Bestände beziehen sich auf den aktuellen Stand. Bewegungen folgen dem Buchungstag im Filterzeitraum. Automatikquote = automatisch fest zugeordnete relevante Eingänge geteilt durch alle gebuchten relevanten Eingänge einschließlich ungeklärter Eingänge. Keine Vormerkungen, doppelten Nachweise oder irrelevanten Eingänge. Bei leerem Nenner „–“. Rückzahlungsrest = Vorschläge minus fest verbuchte Ausgänge je Vorgang. Rücklastschriften getrennt nach bestätigt und Verdacht. Keine währungsübergreifenden Summen. Unbekannte Verkaufskanäle separat ausweisen.


## 7. Verträge und Sicherheit

Geplante Admin-API unter `/api/moorl-ebics/v2`. Alle Fachrechte beziehen sich auf `moorl_ebics_account:<Recht>`. Shopware-Rollen für Lesen, Sachbearbeitung und Einrichtung mit getrennt vergebbaren Rechten registrieren. Konto- und Verkaufskanalzugriff bei Suche, Detail, Export und jedem Befehl prüfen. Bei geteilten Konten dürfen nicht berechtigte Kanalnutzer keine ungeklärten Gegenparteien sehen.

| Methoden und Pfade | Rechte und Ergebnis |
|---|---|
| GET `/dashboard`, `/statistics`, `/entries`, `/cases`, `/repayments` | `dashboard`, `statistics` oder `review`. Maskierte, serverseitig gefilterte Ergebnisse |
| GET `/entries/{id}`, `/entries/{id}/candidates`, `/targets/{id}` | `review`. Beleg, erlaubte Kandidaten, Einzelbeträge und Änderungsversion |
| POST `/entries/{id}/preview` und `/entries/{id}/assign` | `assign`. `targetId`, optional `repaymentId` oder `originalAllocationId`, Grund. Vorschau ohne Buchung, dann Bestätigung mit Versionen |
| POST `/entries/{id}/ignore` oder `/reopen`, `/cases/{id}/resolve` | `classify` oder `resolve`. Grund erforderlich. Geschützte Fälle ablehnen |
| GET `/collections` und `/collections/{id}` | `collection_read`. Einzug, Fälligkeit, Bankantwort und verknüpfter Umsatz |
| POST `/collections/{id}/resume` | `collection_authorize`. Nur die gebundene Bankfreigabe desselben Auftrags fortsetzen. Separat vom Abrufrecht und ohne Eingabe neuer Auftragsdaten |
| POST `/targets/{id}/repayments`, `/repayments/{id}/note` | `suggest`. Vorschlag oder Vermerk. Keine Sendefunktion |
| POST `/connections/{id}/setup`, `/connections/{id}/test`, `/feeds/{id}/sync`, `/runs/{id}/resume` | `configure`, `sync` bzw. `authenticate`. 202 mit Lauf-ID bei asynchronem Abruf. Keine Geheimnisse im Ergebnis |
| POST `/rules/preview`, `/rules/apply`, `/repayments/{id}/reveal` | `rules` bzw. `sensitive`. Begründeter, protokollierter Abruf geschützter Daten |

Jeder schreibende Befehl verlangt serverseitiges `_acl`, berechtigten Akteur, eindeutige Anforderungs-ID, erwartete Version und eine validierte Nutzlast. Wiederholung desselben Befehls liefert das gesicherte Ergebnis. Geänderter Inhalt unter derselben ID oder Konkurrenz liefert 409, fehlendes Recht 403, ungültige Zuordnung 422. Keine Anmeldedaten im Audit. Auch das Shopware-Sync-API, automatische DAL-Endpunkte und alte URLs prüfen.

Schlüssel und PIN außerhalb der frei lesbaren SystemConfig halten. Getrennte, verschlüsselte Ablage pro Zugang, Schlüsselmaterial außerhalb der Datenbank, kontrollierter Wechsel und gesicherte Wiederherstellung. TLS-Prüfung, erlaubte Bankendpunkte, begrenzte Antwort-, ZIP- und XML-Größen, keine externen XML-Entitäten. Bankdaten im Admin nur als Text rendern. Standardmäßig maskierte IBAN, kein Roh-XML oder TAN-Inhalt in Logs, Mails oder Exporten. Aufbewahrung für Belege, personenbezogene Felder, Diagnose und temporäre Dialoge getrennt definieren und vor Betrieb fachlich prüfen. Keine manuelle Umsatzlöschung.

### Checkout, Mandate und Flows

- Vorkasse und Rechnung zeigen die zum Zahlungsziel gespeicherten Angaben. Bei Bestellungen nicht von der gerade im Kontext ausgewählten Zahlungsart abhängen. Bei parallelem `MoorlBankConnection` doppelte Bankblöcke und abweichende Mailangaben im Integrationstest prüfen.
- Mandate für den SEPA-Einzug im Checkout neu erfassen und geschützt speichern. Typ, Gläubiger, eindeutige Referenz, Erteilungstext, Widerruf, Sperre und Gültigkeit prüfen. Die strikte Limitgrenze `Betrag < Limit` mit `0 = unbegrenzt` prüfen und beschriften. Kein Fortschreiben von „zuletzt genutzt“ durch Bestellung allein. Zahlungsart nur anbieten, wenn ein geeigneter Einzugszugang vorhanden ist.
- Neue versionierte Flow-Ereignisse unter `moorl_ebics.v2.` für `collection.auth_required`, `collection.rejected`, `collection.uncertain`, `payment.partial`, `payment.paid`, `entry.unassigned`, `repayment.suggested`, `repayment.matched`, `return.detected`, `status.conflict` und `connection.auth_required`. Erteilung und Widerruf von Mandaten als `mandate.granted` und `mandate.revoked` im selben Namensraum melden. IDs persistierter Objekte, echte Kanalzuordnung soweit vorhanden, sonst Administrationskontext. Benachrichtigung je fachlichem Übergang, kein erneutes Paid bei Überschussausgleich. Interne Hinweise von der erforderlichen Vorabinformation an den Zahler trennen.
- Bei Installation, Vorschau und Wiederholung bereits verarbeiteter Ereignisse weder Mails noch nachträgliche Statuswechsel auslösen. Bestehende Shopware-Flows für Zahlungsstatus beim Produktivstart mitprüfen.

## 8. Freigabekriterien

Die Umsetzung ist abnahmefähig, wenn alle Fälle des [Prüfkatalogs](Datenmodell.md#prüfkatalog) sowie die Neuinstallation in einer Shopware-Testumgebung ohne vorherige Plugin-Version nachgewiesen sind. Vor Produktivbetrieb je Bankprofil einen autorisierten Lesetest mit Referenzauszug durchführen. Bei Einzugsprofilen zusätzlich Einreichung, Bankfreigabe, Ablehnung, Gutschrift und Rücklauf in einer geeigneten Testumgebung nachweisen. Offene Voraussetzungen sind Produktkennung für FinTS, verfügbare Auszugsprofile der Zielbanken und die betriebliche Festlegung zur Aufbewahrung von Bankbelegen.

Der SEPA-Einzug ist Teil von 2.7.0. Vorgeschlagene Produktentscheidungen bleiben die führende Abrufquelle je Konto, das einzelne Ziel pro Umsatz und die standardmäßig ausgeschaltete Frist.
