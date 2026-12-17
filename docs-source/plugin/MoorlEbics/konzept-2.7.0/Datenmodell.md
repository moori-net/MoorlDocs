# Datenmodell und Migration für MoorlEbics 2.7.0

[Zum Fachkonzept](README.md) · [Zum Umsetzungsplan](../superpowers/plans/2026-12-17-moorl-ebics-2.7.0.md)

**Entwurf für die neue Basismigration.** Die hier beschriebenen Tabellen existieren im Altstand noch nicht. Die Gliederung beantwortet vier getrennte Fragen. Welches Konto gehört zum Shop? Was hat die Bank geliefert? Welcher Zahlungsversuch ist gemeint? Welche Entscheidung wurde getroffen?

## Beziehungen

```mermaid
erDiagram
    CONNECTION ||--o{ FEED : liefert
    ACCOUNT ||--o{ FEED : hat
    ACCOUNT ||--o{ ROUTE : bedient
    FEED ||--o{ CURSOR : trennt
    FEED ||--o{ RUN : startet
    RUN ||--o{ DOCUMENT : importiert
    DOCUMENT ||--o{ OBSERVATION : enthaelt
    ENTRY o|--|{ OBSERVATION : belegt
    ACCOUNT ||--o{ ENTRY : fuehrt
    ENTRY ||--o{ ENTRY_KEY : identifiziert
    ENTRY ||--|| REVIEW : klassifiziert
    ORDER_TRANSACTION o|--o| TARGET : referenziert
    ACCOUNT ||--o{ TARGET : erwartet
    MANDATE o|--o{ TARGET : dokumentiert
    TARGET ||--o{ COLLECTION : plant
    MANDATE ||--o{ COLLECTION : autorisiert
    FEED ||--o{ COLLECTION : uebermittelt
    COLLECTION o|--o| ALLOCATION : belegt
    TARGET ||--o{ ALLOCATION : sammelt
    ENTRY ||--o| ALLOCATION : bindet
    TARGET ||--o{ REPAYMENT : erwartet
    REPAYMENT o|--o{ ALLOCATION : gleicht_aus
    ALLOCATION o|--o{ ALLOCATION : ursprung
    ENTRY o|--o{ ISSUE : betrifft
    TARGET o|--o{ ISSUE : betrifft
    RULE o|--o{ REVIEW : erklaert
    AUDIT ||--o{ OUTBOX : meldet
```

Ein Konto kann viele Zugänge haben. Mehrere Auszüge können denselben Umsatz belegen. Viele Umsätze können auf denselben Zahlungsversuch einzahlen. **Die fachliche Grenze ist `UNIQUE(allocation.entry_id)`.** Das historische Ziel bleibt auch bei einer späteren Rückgabe bestehen. Das Diagramm zeigt die Hauptbeziehungen. Betriebsdaten und Zugangsdialoge sind unten beschrieben.

### Konventionen

- Alle eigenen Tabellennamen erhalten `moorl_ebics_` vor dem unten angegebenen Namen. Zum Beispiel `moorl_ebics_entry`. `order_transaction` gehört Shopware.
- ID und Referenzen sind `BINARY(16)`, pro Tabelle `id` als PK und `created_at DATETIME(3)` UTC. Veränderliche Tabellen zusätzlich `updated_at` und `revision BIGINT` für konkurrierende Befehle. `?` = nullable, `U` = eindeutiger Schlüssel, `I` = Index. Kurze Codes als `VARCHAR(32)` mit geschlossener Werteliste. Datumsfelder der Bank als `DATE`, Originalzeit und Offset im Beleg erhalten.
- Beträge `*_minor BIGINT`, Einzelbeträge positiv, Gebühren ≥ 0. Vorzeichen aus `direction = credit | debit`. `currency_code CHAR(3)` in Großbuchstaben und `scale TINYINT UNSIGNED`. API überträgt große Integer als Dezimalstrings. Keine Gleitkomma-Summen im Browser.
- Identitäts- und Abgleichschlüssel als `BINARY(32)`. Sensible Suchwerte wie Gegen-IBAN mit getrenntem serverseitigem HMAC-Schlüssel indizieren. Verschlüsselte Inhalte mit Schlüsselversion und authentifizierter Verschlüsselung speichern. Bei Schlüsselrotation Vergleichsindex kontrolliert neu aufbauen. Kein Klartext aus Bankbelegen im allgemeinen Suchindex.
- Fachliche Fremdschlüssel `ON DELETE RESTRICT`, kein `CASCADE` für Zahlungen. Konfiguration deaktivieren. Shopware-Verweise mit Löschmöglichkeit über nullable Live-FK und unabhängigen Snapshot schützen. Nutzerkennung im Audit pseudonymisiert erhalten. Kein Kunde als Eigentümer eines Bankumsatzes.

## A. Zugänge und Checkout

| Tabelle | Wesentliche Spalten | Schlüssel und Regeln |
|---|---|---|
| `connection` | `name, protocol, state, endpoint, settings, secret_ref?, capability_snapshot?, tested_at?, error_code?` | `protocol = ebics \| fints` unveränderbar. `I(state, protocol)`. `settings` enthält nur je Protokoll validierte Konfiguration. |
| `account` | `name, active, iban_key, iban_cipher, iban_tail, holder, bic?, currency_code, scale, timezone, creditor_id?, primary_feed_id?, cutover_at?` | `U(iban_key, currency_code)`. Nach erstem Beleg Identität unveränderbar. Vor Aktivierung führende Quelle verlangen. |
| `feed` | `connection_id, account_id, external_account_key, enabled, start_on, profile, verified_at?` | `U(connection_id, account_id)` und `U(id, account_id)`. Nur `account.primary_feed_id` bestimmt die führende Quelle. |
| `route` | `sales_channel_id, payment_method_id, currency_code, account_id, kind, active, collection_feed_id?` | `U(sales_channel_id, payment_method_id, currency_code)`. Auswahl eindeutig. Art `advance`, `invoice` oder `direct_debit`. Fremdschlüssel zu Kanal und Zahlungsart. Nur bei Lastschrift ist genau ein Einzugszugang Pflicht. FK `(collection_feed_id, account_id) → feed(id, account_id)`. Änderung betrifft künftige Ziele. |
| `mandate` | `customer_id?, creditor_id, reference, scheme, usage_type, debtor_cipher, debtor_key, text_cipher?, granted_at, valid_until?, revoked_at?, blocked_at?, last_confirmed_use_at?` | `U(creditor_id, reference)`, `I(customer_id, revoked_at)`. Kunden-FK `SET NULL`. Nutzungsart einmalig oder wiederkehrend. Nur vollständig dokumentierte Mandate für Einzüge zulassen. |
| `rule` | `scope_key, account_id?, kind, iban_key, iban_cipher, iban_tail, label, active, valid_from` | `U(scope_key, kind, iban_key)`. Nicht-nullbarer Scope aus Konto-ID oder reserviertem globalem Wert. Für 2.7.0 `kind = ignore_sender_iban`. Änderung mit Version im Audit. |

Erst `account` ohne führende Quelle anlegen, dann `feed`. Nach Erstellung beider Tabellen `account(primary_feed_id, id) → feed(id, account_id)` als zusammengesetzten FK ergänzen. Beim Wechsel die Kontozeile sperren, Importgrenze festhalten und Zugriff des alten Laufs über die Revision entziehen. Die Kontrollquelle bleibt lesbar.

`connection.settings` enthält für EBICS Host, Partner, Teilnehmer, Gruppe, Version und Land, für FinTS Bankkennung, Login-Referenz und Verfahren. Keyring, PIN, Dialogdaten und Bankbrief liegen getrennt vom generischen DAL-Zugriff. Frist, Zeitplan, Kontenpräferenzen und Benachrichtigungseinstellungen erhalten klar getrennte Gültigkeitsbereiche. Die IBAN-Liste im Konfigurationsscreen schreibt über den Regeldienst in `rule`. Keine zweite Liste in SystemConfig.


## B. Abruf und Herkunft

| Tabelle | Wesentliche Spalten | Schlüssel und Regeln |
|---|---|---|
| `cursor` | `feed_id, stream, complete_through?, continuation_ref?, last_success_at?, last_run_id?` | `U(feed_id, stream)`. Separate Fortschritte z. B. für EBICS 053 und 052. `complete_through` bezieht sich auf den bestätigten Abrufzeitraum. |
| `run` | `feed_id, stream, trigger_kind, from_date, to_date, state, started_at, finished_at?, auth_ref?, auth_expires_at?, auth_owner?, counts, error_code?, account_revision` | `I(feed_id, stream, started_at)` und `I(state, auth_expires_at)`. Laufzustände `queued, running, waiting_auth, failed, cancelled, complete`. Nur temporäre Referenz auf geschützte Dialogdaten. |
| `document` | `run_id, feed_id, statement_ref?, sequence_no?, format, checksum, private_ref, from_date?, to_date?, parser_version` | `U(feed_id, checksum)` für das entpackte Einzelkonto-Dokument. Erster Lauf als Herkunft, weitere Abrufe im Laufprotokoll. |
| `observation` | `document_id, position_key, source_status, raw_ref, observed_at, entry_id?, result, fingerprint` | `U(document_id, position_key)`, `I(entry_id)` und `I(fingerprint)`. Position enthält Auszugs-, Eintrags- und Detailindex. `entry_id` darf einmal von NULL auf einen Wert wechseln. |
| `entry` | `account_id, direction, amount_minor, currency_code, scale, booked_on, value_on?, first_seen_at, counterparty_key?, counterparty_cipher?, purpose_cipher?, reference_tokens, bank_code?, reversal, return_code?, original_ref?, end_to_end_id?, mandate_ref?, fingerprint` | Unveränderbare gebuchte Bankbewegung. `I(account_id, booked_on, id)`, `I(account_id, fingerprint)`, `I(account_id, end_to_end_id)`. Referenz-Tokens nur für die fachliche Suche. |
| `entry_key` | `account_id, namespace, key_digest, entry_id` | `U(account_id, namespace, key_digest)`. Nur belastbare Bankidentitäten, ggf. mit bankfachlichem Geltungszeitraum und Einzelpostenkennung. Mehrere bestätigte Schlüssel je Umsatz zulässig. |

**Identität in vier Schritten**

1. Identisches Dokument und dieselbe Position bedeuten Wiederholung. Überschneidende Dokumente werden positionsweise geprüft. Ein bereits verknüpfter Nachweis löst keine weitere Zuordnung aus.
2. Stabile Einzelpostenreferenz bankprofilspezifisch bestimmen, etwa `AcctSvcrRef` auf Transaktionsebene. Ein Sammelkopf, `NOTPROVIDED`, Bestellnummer oder wiederverwendbare End-to-End-ID sind allein kein Schlüssel. Gleiches Konto und bestätigter Schlüssel mit gleichen Kerndaten verknüpfen nur einen weiteren Nachweis. Widerspruch erzeugt Klärfall.
3. Ohne verlässliche ID dient ein Fingerabdruck aus Konto, Richtung, Betrag, Währung, Datum, Gegenpartei und normalisierter Referenz als Suchhilfe. Kein Unique-Zwang auf diesem Wert. Verschiedene belastbare IDs derselben führenden Quelle können zwei echte gleiche Teilzahlungen belegen. Unsichere Wiederholungen und alternative Quellen bleiben als Nachweise in Prüfung. Eine zuerst gelieferte Kontrollbuchung später mit der führenden Quelle zusammenführen.
4. Zum Quellenwechsel den überlappenden Zeitraum vorschauen. Alte und neue Referenzen über nachgewiesene Übereinstimmung verbinden. Unsichere Fälle als „gleicher Umsatz“ oder „eigenständiger Umsatz“ vor der ersten Zuordnung entscheiden. Keine nachträgliche Zusammenlegung fest zugeordneter Umsätze. Bereits erfasste Vormerkungen beeinflussen nie den Saldo.

## C. Zahlungsziele und Entscheidungen

| Tabelle | Wesentliche Spalten | Schlüssel und Regeln |
|---|---|---|
| `target` | `account_id, source_tx_id, source_version_id, order_transaction_id?, order_transaction_version_id?, order_id_snapshot, order_number, sales_channel_id_snapshot, payment_method_id_snapshot, kind, mandate_id?, reference, expected_minor, currency_code, scale, state, last_projected_state?, projected_revision?` | `U(source_tx_id, source_version_id)`, `U(reference)`, `I(account_id, currency_code, order_number)`. `state = active, replaced, cancelled, conflict, closed`. |
| `review` | `entry_id, status, reason_code?, rule_id?, rule_revision?, due_at?, hold, decided_at?, actor_ref?` | `U(entry_id)` und `I(status, hold, due_at)`. `unmatched → review / irrelevant / assigned`. `irrelevant → review` nur manuell. `assigned` ist endgültig. |
| `collection` | `target_id, mandate_id, feed_id, account_id, plan_no, active_slot?, amount_minor, currency_code, scheme, sequence_type, due_on, submit_at, notice_sent_at?, notice_ref?, state, message_id, payment_info_id, end_to_end_id, payload_digest?, submitted_at?, bank_ref?, response_code?, auth_ref?, auth_expires_at?, auth_owner?` | `U(target_id, plan_no)`, `U(target_id, active_slot)`, `U(end_to_end_id)`, `U(message_id)`, `U(payment_info_id)`, `I(state, submit_at)`. Eigener Einzugsauftrag mit eingefrorenem Mandats- und Kontobezug. |
| `repayment` | `target_id, origin_allocation_id, kind, amount_minor, reference, recipient_key?, recipient_cipher?, state, noted_at?, remind_at?, creation_key` | `U(reference)`, `U(creation_key)`, `I(target_id, state)`. `kind = surplus \| purchase`. `suggested → noted / partial / matched / review`. „Notiert“ ist optional. |
| `allocation` | `entry_id, target_id, kind, principal_minor, fee_minor, original_allocation_id?, repayment_id?, collection_id?, method, reason_code, actor_ref?, decided_at` | `U(entry_id)`, `U(collection_id)`, `I(target_id, decided_at)`, `I(repayment_id)`, `I(original_allocation_id)`. Append-only. `method = automatic, manual`. |
| `issue` | `issue_key, kind, priority, status, account_id?, run_id?, observation_id?, entry_id?, target_id?, repayment_id?, collection_id?, owner_id?, due_at?, resolution?, resolved_at?` | `U(issue_key)` pro Ursache und Ursprung, `I(account_id, status, priority, created_at)`. Bearbeitungsstatus unabhängig von der Bindung. Ein Rücklastschriftfall bleibt nach Zuordnung offen. |


### Einzug und Banknachweis

Die Tabelle `moorl_ebics_collection` führt den SEPA-Auftrag unabhängig vom Zahlungsziel und vom gebuchten Umsatz. Ein erfolgreicher Einzug erzeugt genau eine Einnahmenzuordnung mit `collection_id`. Zusätzliche Überweisungen desselben Kunden bekommen eigene Zuordnungen ohne diese ID. Einen Einzug niemals als `repayment` speichern. Bei Rücklastschrift auf die ursprüngliche Zuordnung zeigen.

| Auftragsstatus | Verhalten |
|---|---|
| `planned` | Mandat und Zugang zugeordnet, Betrag und Fälligkeit geplant. Vorabinformation mit Mitteilungsnachweis ausstehend. |
| `ready` | Vorabinformation für diese Version belegt. Einzug erst im Einreichungsfenster nach erneuter Prüfung. |
| `submitting` | Auftrag exklusiv für die Bankübermittlung reserviert. Kein zweiter Worker darf ihn übernehmen. |
| `waiting_auth` | Nur denselben Auftrag mit passender Bankfreigabe, berechtigter Sitzung und unverändertem Nutzlast-Hash fortsetzen. |
| `submitted` | Übermittlung bestätigt. Gutschrift steht noch aus. |
| `uncertain` | Bankwirkung unklar, z. B. Timeout nach Versand. Auftrag gesperrt, Klärfall mit bankseitiger Referenz. |
| `rejected` | Ablehnung nachgewiesen. Keine Zahlung, Klärfall ohne automatischen Neuversand. |
| `cancelled` | Nur vor Übermittlung sicher verworfener Plan, etwa bei vorzeitiger Bezahlung oder Widerruf. |
| `booked` | Eindeutig gebuchte Gutschrift und feste Zuordnung vorhanden. Eine spätere Rücklastschrift wird als eigene Gegenbewegung erfasst. |

`active_slot` ist 1 für den geschützten Auftrag und NULL für sicher vor Versand verworfene Pläne. Ein Unique-Index verhindert zwei gleichzeitig einziehbare Aufträge je Ziel. Auch `submitted`, `uncertain`, `rejected` und `booked` bleiben gesperrt. Kein automatischer Neueinzug nach Ablehnung oder Rückgabe. Nach einem echten Zahlungsartwechsel prüfen, ob der vorherige Versuch derselben Bestellung bereits eingereicht wurde. Bei Unsicherheit alle weiteren Einzüge für diese Forderung blockieren.

**Einreichung in drei Schritten**

1. Der eigene Task `moorl_ebics.collect` liest fällige `ready`-Aufträge. Konto, Zahlungsziel, Mandat und Auftrag in einheitlicher Reihenfolge sperren. Live-Versuch, Mandatsnutzung einschließlich Einmalmandat, Zahlungsstand, Fälligkeit, Vorabinformation, Kontoinhaber und Einzugsberechtigung nochmals prüfen. Gleichzeitige Reservierung eines Einmalmandats für ein weiteres Ziel verhindern. Bei verändertem Rest vor Versand den bisherigen Plan unveränderlich dokumentieren und abbrechen. Nur bei positivem Rest neu planen und erneut informieren.
2. Auftragsdaten vor Übermittlung fixieren, den Zugang an dasselbe Eigenkonto binden und per bedingtem Update `ready → submitting` genau einmal reservieren. Erst nach Commit das Bankprotokoll aufrufen. Ein Lauf des normalen Abruf-Tasks darf diesen Vorgang niemals auslösen. Keine Wiederholung über einen zweiten Zugang oder eine allgemeine Retry-Queue.
3. Antwort und Audit zusammen sichern. Nur bestätigte Fortsetzung des laufenden Freigabedialogs zulassen. Einen nach Absturz verwaisten `submitting`-Auftrag in `uncertain` überführen. Eine zweifelsfrei zugeordnete Gutschrift kann auch bei verlorener Antwort den Einzug belegen. `booked` und `allocation` atomar schreiben. Verspätete Antworten dürfen den Status nicht zurücksetzen.

Die Live-Referenz `(order_transaction_id, order_transaction_version_id) → order_transaction(id, version_id) ON DELETE SET NULL` hat zwei nullable Spalten. `source_tx_id` und `source_version_id` bleiben als unveränderliche Kopie bestehen. Bei gelöschtem Ziel keine erneute Verknüpfung oder Statusänderung. Nur `Defaults::LIVE_VERSION` zulassen. Je nach DAL-Einsatz `ReferenceVersionField` mitprüfen. Die Bankhistorie hängt weder an `customer` noch an einer löschbaren Währungsassoziation.

| `allocation.kind` | Geldrichtung | Referenzen und Betrag |
|---|---|---|
| `receipt` | credit | Bei SEPA-Einzug `collection_id` des bestätigten Auftrags. Keine Vorgängerzuordnung. Ganzer Eingang als Hauptbetrag, Gebühr 0. |
| `surplus_return` | debit | Passende `repayment` vom Typ `surplus` und deren Eingang. Nur den offenen Überschuss mindern. |
| `purchase_refund` | debit | Passende `repayment` vom Typ `purchase` und deren Eingang. Nur belegten Kaufpreis zurückzahlen. |
| `direct_debit_return` | debit | `original_allocation_id` muss zu einem bestätigten Lastschrifteingang desselben Ziels gehören. Keine `repayment_id`. Hauptbetrag und nachgewiesene Gebühr getrennt. |

Für jede Zuordnung gilt `principal_minor + fee_minor = entry.amount_minor`. `principal_minor > 0`. Alle Referenzen müssen dasselbe Ziel, Konto und dieselbe Währung haben. Kein Überschreiten des noch rückführbaren Ursprungsbetrags. Offene Reservierungen über mehrere Vorschläge unter Sperre beachten. Bei mehreren ursprünglichen Zahlern getrennte Vorschläge für die jeweiligen Anteile. Keine Vermischung von Empfängern. SQL-Checks für zeileninterne Werte, zusammengesetzte FKs für Zielgleichheit, Transaktionsprüfung für Summen über mehrere Zeilen. `repayment` und `allocation` mit nachgelagertem FK für die zyklische Referenz aufbauen.

## D. Nachweis und Betrieb

| Tabelle | Wesentliche Spalten | Schlüssel und Regeln |
|---|---|---|
| `audit` | `command_key, request_digest, actor_type, actor_ref?, action, subject_type, subject_id, reason_code, context_safe, result_ref?, occurred_at` | `U(command_key)`, `I(subject_type, subject_id, occurred_at)`. Unveränderbare Entscheidung mit Regel- oder Algorithmusversion, IDs, Vorher-/Nachherwerten und Grund. Keine Zugangsdaten. |
| `outbox` | `audit_id, topic, event_key, subject_id, subject_revision, state, attempts, available_at, lease_until?, processed_at?, error_code?` | `U(event_key)`, `I(state, available_at)`. Dauerhafte Arbeitsaufträge für Matching, Statusprojektion und Benachrichtigung. Kein Versand an Banken über diese allgemeine Warteschlange. Die Lastschrifteinreichung verwendet ausschließlich `collection`. |

**Umfang** · Die Abschnitte A, B und C enthalten jeweils sechs Tabellen, Abschnitt D enthält zwei.

**Schreibgrenze** · Nur die Konfiguration braucht bearbeitbare Foundation-Entitäten. Geldbewegungen, Nachweise, Zuordnungen, klärungsbezogene Befehle und Audit über interne DBAL-Repositories und explizite Lese- und Befehls-API abbilden. Für `entry` und `allocation` keine Datenänderung und keine Löschmethode anbieten. Keine generische DAL-Definition mit freien Sync-Schreibrechten. Keine Standardaktionen aus Import/Export, UI oder API. Tests schließen direkte und verschachtelte Schreibwege ein. Administrativer Datenbankzugriff außerhalb des Plugins liegt außerhalb dieser Zusicherung.

### Transaktionsgrenzen

1. **Import** · Abruf ohne offene SQL-Sperre. Dokument und Beobachtungen dauerhaft hinterlegen. Unter Kontosperre die führende Quelle und ihre Revision prüfen. `entry` zuerst einfügen, danach `entry_key`, `review` und Abgleichauftrag im selben Commit sichern. Bei konkurrierendem Unique-Konflikt zurückrollen und vorhandene Identität neu lesen. Erst nach allen Seiten den Cursor aktualisieren.
2. **Zuordnung** · Automatik, Admin und Fristlauf nutzen dieselbe Sperrreihenfolge. Kurze Transaktion, `review` und anschließend betroffene `target`-Zeilen nach ID sowie Vorschläge und Ursprungszuordnung mit `FOR UPDATE` lesen. Anforderungs-ID, Revisionen, Wiederholungen und alle Kandidaten erneut prüfen. Ein konkurrierender Neueintrag eines Ziels muss über dieselbe Kontosperre wie die endgültige Kandidatensuche serialisiert werden. Reihenfolge für alle Dienste daher zuerst Konto, dann Review, Ziele, Mandate, Einzüge, Vorschläge und Zuordnungen.
3. **Festschreibung** · `allocation` einfügen, Summen unter Sperre berechnen, `review` und `target.revision` fortschreiben. Vorschläge, Klärfall, Audit und Outbox im selben Commit speichern. `creation_key` aus Anlass, Ziel und Ursprung, pro manueller Erstattung zusätzlich fachliche Anforderungs-ID. Kein erneuter Vorschlag beim Wiederholen des Imports.
4. **Shopware** · Nach Commit je Ziel serialisiert verarbeiten. Aktuelle Revision und Saldo neu lesen, veraltete Aufträge verwerfen. Bereits erreichter Zielstatus ist Erfolg. Bei unerwartetem Fremdstatus oder unerlaubter Transition genau einen Klärfall eröffnen. Bei technischer Störung zeitversetzt wiederholen. Keine Änderung des Kontobelegs bei Projektionsfehler. Bereits durch das Plugin geschriebene Statusereignisse über Context-Marker erkennen.
5. **Nachrichten** · Stabile Ereignis-ID je fachlichem Übergang. Konsumenten deduplizieren. Zahlungserfolg erst nach erfolgreicher Statusprojektion melden. Zustellung nach Absturz ausdrücklich testen, bei unklarem externem Versand keine blinde zweite Mail. Kontrollen zählen Differenzen zwischen Belegen, Zuordnungen, Saldo, offenem Vorschlag und beobachtetem Shopware-Status.


## Migration ab 2.7.0

**2.7.0 ist die erste Version dieser Datenbankstruktur.** Für eine Neuinstallation liefert das Plugin im regulären Namespace `MoorlEbics\Migration` genau eine Klasse aus.

```text
src/Migration/
└── Migration1797465600BankReconciliation.php
```

Die bisherigen Migrationsdateien `1758565540` bis `1758565545` entfallen vollständig. Es gibt keinen zweiten Migrationsnamespace, keine Fortsetzung der alten Migrationskette, keine Übernahmetabellen und keinen Importbefehl. Das Paket unterstützt keine Aktualisierung einer Installation aus 0.7.x. Die Basismigration liest, ändert und löscht keine Daten einer früheren Plugin-Version.

### Ablauf der Neuinstallation

1. **Schema erstellen.** `update(Connection $connection): void` erzeugt die 20 Tabellen aus A–D. Zuerst unabhängige Tabellen anlegen, danach abhängige Tabellen und zuletzt zyklische Fremdschlüssel und Indizes. `updateDestructive()` bleibt leer.
2. **Abbruch behandeln.** Bei einer unterbrochenen Installation von 2.7.0 bereits erstellte Objekte auf Spalten, Typen und Schlüssel prüfen. Nur fehlende Objekte ergänzen. Bei Widersprüchen mit präziser Meldung abbrechen. Keine Tabellen neu aufbauen oder Zahlungsdaten löschen.
3. **Foundation einrichten.** Erst nach erfolgreicher Schema-Prüfung in `postInstall()` die eigenen Vorlagen, Flow-Definitionen und Standardwerte von 2.7.0 mit eindeutigen IDs anlegen. Wiederholte Aktivierung erzeugt keine Duplikate. `Data::getTables()` und `PLUGIN_TABLES` so trennen, dass ein Reset der Vorlagen keine Bankdaten erfasst.
4. **Leer starten.** Die Administration zeigt die Einrichtung für EBICS und FinTS. Keine vorkonfigurierten Zugänge, Schlüssel, Konten, Mandate, Zuordnungen oder Einzugsaufträge. Die Installation kommuniziert nicht mit Banken und ändert keinen Shopware-Zahlungsstatus.
5. **Betrieb einrichten.** Der Betreiber richtet Zugänge, Konten, Zahlungswege und den ersten Auszugszeitraum ein. Abruf und Einreichung von Lastschriften werden unabhängig aktiviert. Ein normaler Kontoauszugsabruf darf allein keinen Lastschrifteinzug auslösen.

**Wiederinstallation von 2.7.0** · `keepUserData()` respektieren. Bei erhaltenen Tabellen derselben Version die Struktur prüfen und vorhandene feste Bindungen unverändert lassen. Keine manuelle Umsatzlöschung über Reset, generische Foundation-Helfer oder Neuinstallation. Kein pauschales Entfernen eines gemeinsam genutzten Schlüsselverzeichnisses.

## Prüfkatalog

Die Fälle sind Sollverhalten für die Implementierung. Alle Beträge hier in Euro. Zum Testen ausschließlich synthetische oder freigegebene anonymisierte Auszüge verwenden.

| ID | Eingabe oder Störung | Abnahmekriterium |
|---|---|---|
| A01 | Shopware ohne bisherige Plugin-Installation, Abbruch während der DDL-Ausführung, Wiederanlauf | Genau eine Migrationsklasse und 20 eigene Tabellen mit vollständigen Schlüsseln. Kein Bankkontakt |
| A02 | Installation aus dem 2.7.0-Paket und erstmaliges Öffnen der Administration | Leerer Einrichtungsdialog, keine vorbelegten Zugänge, Mandate oder Aufträge. Keine Kundenmails und keine Statusänderungen |
| A03 | Nur EBICS, nur FinTS, getrennte Konten und gleiches Konto über beide | Einrichtung jeweils unabhängig. Gleicher Umsatz einmal im Saldo, beide Nachweise sichtbar |
| A04 | FinTS verlangt TAN bei Anmeldung oder Abruf, dann Timeout oder Weiterführung | Nur ein offener Dialog. Kein Fortschritt bei Abbruch. Fortsetzung nur berechtigt und einmalig |
| A05 | Leere Antwort, EBICS-Fehler, fehlende letzte Seite, unzulässige IBAN oder defektes XML | Nur vollständig erfolgreicher Abruf bewegt Cursor. Andere Konten laufen weiter |
| A06 | Vorgemerkt +40, danach gebucht +40 aus 052 und nochmals 053 | Genau ein gebuchter Eingang und eine Transition |
| A07 | Zwei echte +50 am selben Tag mit separaten stabilen IDs, wiederholte Lieferung, gleiche ID auf anderem Konto | Zwei echte Zahlungen bleiben zwei. Kontoübergreifend keine Kollision. Unsichere Identität in Prüfung |
| A08 | Sammler +100 mit belegten Details +40/+60, danach nicht auflösbarer Sammler | Genau 100 statt 200. Ungeklärte Summe bleibt ohne Zuordnung sichtbar |
| A09 | Soll 100, +40 automatisch, +30 manuell, +30 automatisch | Teilweise bezahlt, teilweise bezahlt, bezahlt. Drei feste Zuordnungen, einmal Paid |
| A10 | Soll 100, +40 und +70, danach −10 mit Rückzahlungsreferenz, Wiederabruf | Ein Vorschlag 10, danach Rest 0. Status bezahlt. Keine Kaufpreiserstattung |
| A11 | Überzahlung 10, −4 und −6 eindeutig, zusätzlicher Ausgang −10 oder falscher Empfänger | Rest 6, dann 0. Zusätzliche oder abweichende Belastung ungeklärt |
| A12 | Ware 100 bezahlt, erwartete Erstattung 20 und später 80 | Erst nach Beleg teilweise erstattet, danach erstattet. Keine erneute Forderung |
| A13 | Lastschrift +100, Rückgabe −103 mit nachgewiesenen 3 Gebühr | Hauptbetrag 100 und Gebühr 3, Chargeback und offener Klärfall. Kein Refund |
| A14 | Freitextverdacht, falsches Original, fehlende Gebührenzerlegung, Rückgabe vor Original | Sichtbarer Verdacht ohne vorschnelle Buchung. Nie über Regeln oder Frist ausblenden |
| A15 | 1048 vs. 10482, zwei Versuche, zwei Referenzen, abweichende Währung, externe Statusänderung | Kein erster Zufallstreffer. Klärung und unveränderter Zielstatus bei Konflikt |
| A16 | Fremd-IBAN mit und ohne Auftrag, verspätetes Ziel, N = 0, N = 30 unmittelbar vor und genau am Ablauf | Abgleich hat Vorrang. Frist ab Import und nur ohne Schutzgrund. Verspäteter Treffer in Klärung. Historie nach Wiederöffnung vorhanden |
| A17 | Doppelklick, Scheduler und Admin gleichzeitig, zwei Teilzahlungen parallel | Eine Bindung je Umsatz. Konsistenter Saldo, eindeutige Vorschläge. Veraltete Vorschau liefert 409 |
| A18 | DELETE, PATCH, Sync-API, alte Refund-/Test-/Cleanup-Routen, Löschung externer Entität | Keine Löschung, Umbuchung oder Bankanweisung. Gesicherte Identität bleibt vorhanden |
| A19 | Absturz nach Fach-Commit oder Shopware-Transition, dann Retry | Kein doppelter Geld- oder Statusvorgang. Fehlende Projektion wird nachgeholt oder sichtbar blockiert |
| A20 | Neuer Datensatz, fehlendes Statistikrecht, nur Leserechte, gesperrtes Mandat, keine Produktkennung | Richtige Tabs und Handlungsoptionen. API erzwingt Rechte. Kein Zugangsdatenleck |
| A21 | Bestellwert 150, tatsächliche Transaktion 75, weiterer Versuch, späterer Wechsel des Kontos | Soll 75, Historie bleibt beim ursprünglichen Konto. Kein zweites Ziel für dieselbe Live-ID |
| A22 | 33,33 + 33,33 + 33,34, weitere Währung mit anderer Skala, gleicher Zeitraum | Kein Rundungsrest. Getrennte Statistiken und korrekte Drilldowns |
| A23 | Fester Eingang, später manuell „erstattet“ in Shopware, Ausführung fehlt | Abweichung sichtbar. Kein Bankauftrag, kein fiktiver Ausgang, kein zweiter Vorschlag |
| A24 | Erneute Aktivierung und Wiederinstallation derselben Version 2.7.0 mit Datenerhalt | Unveränderte Umsätze und feste Zuordnungen, keine doppelten Vorlagen oder Einreichungen |
| A25 | Gültige SEPA-Bestellung mit Vorabinformation, zwei konkurrierende Worker, EBICS und FinTS aktiv | Genau eine Einreichung auf festem Zugang. Keine Auszahlung. Erst die gebuchte Gutschrift setzt „Bezahlt“ |
| A26 | Vor Versand gehen 40 von 100 ein, alternativ Vollzahlung, Widerruf, verbrauchtes Einmalmandat oder Storno | Ursprünglichen Einzug stoppen. Nur 60 nach neuer Information und zulässigem Termin. In den übrigen Fällen kein Einzug |
| A27 | TAN für Lastschrift, unzulässige Abrufberechtigung, Timeout nach Versand, danach Gutschrift | Nur auftragsgebundene Freigabe. Kein Neuversand oder Protokollwechsel. Eindeutiger Beleg löst die Unsicherheit auf |
| A28 | Rücklastschrift nach erfolgreichem Einzug oder Shopware-Status „Erstattet“ | Keine Wiedereinziehung, keine Überweisung. Rücklastschrift im Dashboard |
| A29 | Erster Kontoabruf mit bestehenden Shopware-Bestellungen, aber ohne in 2.7.0 erteilte Mandate | Umsatzimport funktioniert. Keine automatische Mandatserstellung, keine rückwirkenden Lastschriftaufträge |
| A30 | Reiner Lesezugang, nicht unterstütztes B2B-Profil, fehlende Vorabinformation oder verspätete Einreichung | Kein unzulässiger Versand. Ursache sichtbar, regulärer Umsatzabruf bleibt verfügbar |
