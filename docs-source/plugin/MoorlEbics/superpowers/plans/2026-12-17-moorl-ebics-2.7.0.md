# MoorlEbics 2.7.0 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Den Bankabgleich mit EBICS und FinTS für Shopware 6.7 neu aufbauen, den automatischen SEPA-Lastschrifteinzug erhalten und Überweisungen oder Rückerstattungen an Kunden ausschließlich im Banking des Betreibers belassen.

**Architecture:** Ein gemeinsamer Import trennt Konten, Nachweise, Bankumsätze und Shopware-Zahlungsziele. Getrennte Adapter, ein transaktionaler Buchungsdienst und eine nachgelagerte Shopware-Statusprojektion versorgen das Foundation-Adminmodul. Ein separater Einzugsdienst übermittelt ausschließlich mandatsgebundene SEPA-Lastschriften.

**Tech Stack:** PHP 8.2+, Shopware Core `~6.7.15`, MoorlFoundation `~1.7.117`, Doctrine DBAL, Shopware DAL, Symfony Messenger, Vue/Shopware Administration und Twig. EBICS 3.0/GBIC und FinTS 3.0 PIN/TAN.

**Spec:** [Fachkonzept](../../konzept-2.7.0/README.md) · [Datenmodell und Prüfkatalog](../../konzept-2.7.0/Datenmodell.md) · [Admin-Entwurf](../../konzept-2.7.0/Admin.html)

## Global Constraints

- Plugin `MoorlEbics`, Paket `moorl/ebics`, Startversion `2.7.0` als Neuinstallation ohne Abwärtskompatibilität. Genau eine Basismigration unter `src/Migration/`. Kein Updatepfad von 0.7.x und kein Altimport.
- Als Zahlungsauftrag ausschließlich den Einzug einer gültig mandatierten SEPA-Lastschrift zulassen. Keine Überweisungen, Auszahlungen, produktiven Testbuchungen, manuellen Löschungen oder Änderungen endgültiger Zuordnungen.
- Je gebuchtem Umsatz höchstens ein Ziel. Mehrere Eingänge je Ziel. Alle Beträge in kleinsten Währungseinheiten. Ein einheitlicher Buchungsdienst für Automatik und Admin.
- Kein Echtbankzugriff in automatisierten Tests. Nur getrennte Testdatenbank mit synthetischen oder anonymisierten Daten. Keine Secrets in Fixtures oder Logs.
- Die Entwurfsentscheidungen aus Abschnitt 1 gelten für diesen Plan. Die Checkboxen beschreiben zukünftige Arbeit.

## Review Focus

1. Zwei Quellen melden dasselbe Geld mit verschiedenen Schlüsseln. Nur ein Umsatz zählt, beide Nachweise bleiben erhalten. Siehe Aufgabe 4.
2. Zwei legitime 50-Euro-Zahlungen sehen identisch aus. Mit separaten belastbaren IDs zählen beide. Siehe Aufgaben 4 und 7.
3. Beim ersten Kontoabruf existieren Shopware-Bestellungen ohne Mandat. Der Abruf darf keine Lastschrift einreichen. Siehe Aufgabe 12.
4. Eine Lastschriftrückgabe enthält eine Gebühr und die Gegen-IBAN steht auf der Ausschlussliste. Vorrang für die Rückgabe und die Klärung. Siehe Aufgaben 8 und 9.
5. Nach der letzten Teilzahlung stürzt der Worker zwischen Shopware-Transition und Quittung ab. Der Wiederanlauf erzeugt keine zweite Transition. Siehe Aufgabe 10.

---

## Arbeitsweise und Dateigrenzen

Alle Pfade relativ zu `custom/plugins/MoorlEbics`. `A/` steht für `src/Resources/app/administration/src/`. Neue PHP-Dienste jeweils unter `src/Resources/config/services.xml` verdrahten. Die Namen der DTOs in Signaturen entsprechen gleichnamigen Dateien im angegebenen Fachverzeichnis. IDs an PHP-Grenzen als Shopware-Hexstrings, in SQL binär. Geplante Tests verwenden die A-Nummern des Prüfkatalogs als Datensätze.

Einmalig in Aufgabe 1 `phpunit.xml.dist` und `tests/bootstrap.php` für eine isolierte Shopware-Testumgebung anlegen. Den folgenden Aufruf pro PHP-Aufgabe zuerst mit dem angegebenen Filter rot, nach der Implementierung grün ausführen. Fehler aufgrund einer fehlenden Testumgebung zählen nicht als fachlich roter Test.

```powershell
$env:APP_ENV = 'test'
php ../../../vendor/bin/phpunit -c phpunit.xml.dist --filter BankBoundaryTest
```

Vor jeder Übernahme nur die zur Aufgabe gehörenden Dateien prüfen und den Stand getrennt versionieren. Die Vorschläge für Commit-Titel sind keine bereits ausgeführten Commits.

### Task 1: Kundenauszahlungen und Löschpfade entfernen, Lastschriftzugriff trennen

**Bestand** · `src/MoorlEbics.php`, `src/Core/Service/{EbicsService,EbicsOrderService,PaymentBooker}.php`, `src/Core/Checkout/CheckoutSubscriber.php`, `src/Core/Content/Transaction/TransactionSubscriber.php`, `src/Administration/Controller/EbicsController.php`, `src/Core/Builder/`, `src/Resources/config/{builder,services,config,routes}.xml`, `A/main.js`, `A/module/moorl-ebics-transaction/`.

- [ ] `tests/Integration/BankBoundaryTest.php` mit `testStatusAndReadSyncCannotSubmitBankOrders` und `testNoDeleteOrTestBookingRoutes` anlegen. A18/A23/A28. Für Statuswechsel, Zahlungsvorschläge und Abruf erwartet der Bank-Spy `assertSame([], $spy->paymentOrders)` und unbekannte alte Schreibpfade.
- [ ] Filter `BankBoundaryTest` ausführen. Rot wegen vorhandenem Sender oder Controller.
- [ ] `CustomerCreditTransferBuilder`, SCT/`pain.001`, Test-, Lösch-, Cleanup-, Refund- und Auszahlungsfreigabewege aus DI, API und Admin entfernen. `CustomerDirectDebitBuilder`, `pain.008` und den SDD-spezifischen BTU-Pfad erhalten und aus dem allgemeinen Sync herauslösen. Keine allgemeine Upload-API. Beim Plugin-Build EBICS als globale Voraussetzung entfernen.
- [ ] Filter erneut ausführen. Grün auch für `refunded` und `chargeback` im Core.
- [ ] Commit `Remove customer transfer execution and isolate direct debit submission`.

### Task 2: Neue Basismigration und Datenzugriff

**Dateien** · `composer.json`, `src/MoorlEbics.php`, `src/Migration/Migration1797465600BankReconciliation.php`, `src/Data/Data.php`, `src/Core/Content/{Account,Connection}/` jeweils mit Definition, Entity und Collection, `src/Core/Banking/JournalStore.php`.

- [ ] `tests/Integration/BankSchemaTest.php` mit `testFreshRetryAndReinstall` und `testEntryBindsOnce` für A01/A18/A24 anlegen. Die zweite Bindung desselben Umsatzes muss `UniqueConstraintViolationException` auslösen.
- [ ] Filter `BankSchemaTest` ausführen und fehlende neue Tabellen bestätigen.
- [ ] Die sechs bisherigen PHP-Migrationen `1758565540` bis `1758565545` in `src/Migration/` entfernen. Den unveränderten Shopware-Standardnamespace `MoorlEbics\Migration` verwenden. Keine Ersatzklassen, keine Skripte für alte Tabellen oder Migrationseinträge.
- [ ] Manifest auf `2.7.0` setzen. `Migration1797465600BankReconciliation::update(Connection $connection): void` mit den 20 Tabellen aus A–D und leerem `updateDestructive()` implementieren. Foundation-Daten in `postInstall()` erst nach Schema-Prüfung initialisieren. Keine pauschale Tabellen- oder Verzeichnislöschung.
- [ ] `JournalStore::appendEntry(BookedEntry $entry): string` und `appendAllocation(Allocation $allocation): string` als interne Inserts ohne Upsert bauen. Nur die beiden Konfigurationsentitäten regulär registrieren.
- [ ] Filter auf frischer Shopware-Testdatenbank und nach simuliertem Installationsabbruch von 2.7.0 wiederholen. Genau eine Migration, 20 Tabellen und vollständige Schlüssel prüfen.
- [ ] Commit `Introduce the 2.7.0 bank reconciliation schema`.

### Task 3: Konten, Verbindungen und Zahlungsziele

**Dateien** · `src/Core/Banking/{AccountRouter,SecretStore}.php`, `src/Core/Checkout/{CheckoutSubscriber,TargetWriter,TargetReconciler}.php`, `src/Core/Content/SalesChannel/SalesChannelSubscriber.php`, `src/Core/Cart/SepaMandateCartProcessor.php`, `src/Resources/views/plugin/moorl-ebics/{bank,banks}.html.twig`.

- [ ] `tests/Integration/TargetWriterTest.php` für A15/A20/A21 anlegen. `testUsesLiveTransactionPrice` erwartet `assertSame(7500, $target->expectedMinor)` bei Bestellung über 150 und Transaktion über 75.
- [ ] Filter `TargetWriterTest` ausführen. Falsche oder fehlende Zielbildung nachweisen.
- [ ] `AccountRouter::resolve(string $channelId, string $methodId, string $iso): ?Route` und `TargetWriter::ensure(string $transactionId, Context $context): ?string` implementieren. Nur Live-Version, stabile Referenz und Soll-Snapshot. Neue Versuche und Abweichungen per Nachlauf finden. Storefront auf dasselbe Ziel umstellen.
- [ ] `SecretStore::put(string $scope, string $secret): string` und `read(string $reference): string` trennen. Ungültige, widerrufene oder gesperrte Mandate, fehlende Einzugsberechtigung, Einmalmandate und überschrittene bzw. erreichte Limits berücksichtigen.
- [ ] Filter wiederholen. Keine doppelte Zielbildung, keine fremden Konten, keine unzulässigen Mandate.
- [ ] Commit `Route checkout payments to versioned transaction targets`.


### Task 4: Gemeinsamer Import mit Duplikatschutz

**Dateien** · `src/Core/Import/{StatementReader,FetchResult,CamtParser,EntryIdentity,ImportService}.php`, `src/Core/ScheduledTask/{EbicsSyncTask,EbicsSyncTaskHandler}.php`, `src/Resources/config/parser.xml`. `src/Core/Parser/ParserExtension.php` durch protokollfreie Auswertung ersetzen.

- [ ] `tests/Integration/StatementImportTest.php` mit Dokumenten in `tests/Fixtures/Statements/` für A03/A05–A08/A22 schreiben. `testTwoFeedsTwoRealPaymentsOneRepeat` erwartet zwei Eingänge und 10000 Minor Units statt 15000. `testBrokenPagePreservesCursor` erwartet den unveränderten Cursor.
- [ ] Filter `StatementImportTest` rot ausführen.
- [ ] `StatementReader::fetch(FetchRequest $request): FetchResult` für `complete`, `waiting_auth` oder typisierten Fehler definieren. `CamtParser::parse(StatementDocument $document): iterable` liefert `Observation` je Detail. `EntryIdentity::resolve(Observation $item, string $accountId): IdentityDecision` trennt neue, bekannte und unklare Nachweise.
- [ ] `ImportService::run(string $runId): void` mit Queue, drei Tagen Überlappung, Quellensperre, Kontrollquelle, vollständiger Paginierung und getrennten Cursorn bauen. Erst nach persistierten Beobachtungen und Aufträgen fortschreiben. Aktiven Tasknamen `moorl_ebics.sync` nur mit neuem Lesehandler verwenden.
- [ ] Filter grün, einschließlich 052/053, ID-Kollisionen, Sammler und Quellenwechsel.
- [ ] Commit `Normalize statements and preserve source identity`.

### Task 5: EBICS als unabhängige Lesequelle

**Dateien** · `src/Core/Banking/Ebics/{EbicsReader,EbicsSetup}.php`, `src/Core/Service/{EbicsClientFactory,EbicsOrderService}.php`, `src/Resources/config/services.xml`.

- [ ] `tests/Integration/EbicsReaderTest.php` mit `testFetchUsesOnlyAuthorizedDownloads` und `testFailureIsNotAnEmptyStatement` für A03/A05 schreiben. Erwartete Profile EOP/053 und STM/052, keine Initialisierung beim Abruf.
- [ ] Filter `EbicsReaderTest` rot ausführen.
- [ ] `EbicsReader` implementiert `StatementReader`. `EbicsSetup::advance(string $connectionId, SetupStep $step): SetupResult` kapselt ausschließlich Einrichtung. Schlüssel an Zugang binden, Bankbrief und Bankfingerabdruck prüfen. SDK-Version und PHP-Erweiterungen im Paket absichern. Bei fehlendem SDK nur EBICS sperren.
- [ ] Filter grün für Nur-EBICS, bestehende Schlüssel, fehlende Berechtigung und unveränderten Cursor im Fehlerfall.
- [ ] Commit `Separate EBICS setup from statement downloads`.

### Task 6: FinTS mit unterbrechbaren Sitzungen

**Dateien** · `composer.json`, `src/Core/Banking/FinTs/{FinTsReader,FinTsSetup,ChallengeStore}.php`, `src/Administration/Controller/ConnectionController.php` und `src/Resources/config/services.xml`.

- [ ] `tests/Integration/FinTsReaderTest.php` für A03/A04/A20 schreiben. `testExpiredOrReplayedChallengeCannotAdvance` und `testNoProductIdStopsBeforeNetwork` müssen Dialogwiederholung und Netzwerkstart zuverlässig erkennen.
- [ ] Filter `FinTsReaderTest` rot ausführen.
- [ ] Den im Konzept benannten SDK-Kandidaten mit HKCAZ-Fixtures testen, anschließend reproduzierbar im Release-Paket einbinden. Auf identische PSR-4-Namensräume in Shop und Plugin prüfen. Keine doppelte SDK-Instanz laden. PIN/TAN, Medien, Kontoauswahl und Formatprüfung über `FinTsSetup`.
- [ ] `FinTsReader` implementiert `StatementReader` sowie `resume(string $runId, AuthResponse $response): FetchResult`. Getrennte App-Freigabe und TAN mit Laufbindung, Ablauf und einmaliger Fortsetzung sicherstellen. Den Lastschriftauftrag in Aufgabe 7a über eine separate Schnittstelle mit eigenem Freigaberecht führen.
- [ ] Filter grün für Dialogabbruch, Fortsetzung, Mehrseitenabruf, ohne EBICS-Keyring und ohne Geheimnisse im Log.
- [ ] Commit `Support FinTS statement retrieval and resumable authentication`.

### Task 7: Matching, Teilzahlungen und verbindliche Zuordnung

**Dateien** · `src/Core/Reconciliation/{CandidateFinder,Amount,PaymentBalance,AssignmentService}.php`, `src/Administration/Controller/EntryController.php`.

- [ ] `tests/Integration/AssignmentTest.php` mit `testPartialPaymentsAccumulate`, `testAmbiguityWritesNothing` und `testStalePreviewConflicts` für A07/A09/A15/A17/A21/A22. Bei 4000, 3000, 3000 erwartet `assertSame([6000, 3000, 0], $remaining)`.
- [ ] Filter `AssignmentTest` rot ausführen.
- [ ] `CandidateFinder::find(string $entryId): CandidateSet` und `PaymentBalance::forTarget(string $targetId): Balance` implementieren. Token-Grenzen, Konten, ISO-Codes und ersetzte Versuche prüfen. Keine Auswahl nach Reihenfolge. Berechnung nach Fachkonzept Abschnitt 4.
- [ ] `AssignmentService::preview(AssignCommand $command): Preview` und `commit(AssignCommand $command): AllocationResult` für beide Zuordnungswege. Transaktionsgrenzen aus dem Datenmodell, Sperren, Anforderungs-ID, Audit und Outbox einhalten. Bei 409 aktuelle Vorschau nachladen.
- [ ] Filter mit zwei unabhängigen DB-Verbindungen wiederholen. Keine doppelte Zuordnung oder verlorene Teilzahlung.
- [ ] Commit `Match partial payments with immutable allocations`.

### Task 7a: SEPA-Einzug automatisch planen, einreichen und abgleichen

**Dateien** · `src/Core/Collection/{CollectionPlanner,CollectionSubmitter,CollectionGateway,CollectionMatcher}.php`, `src/Core/Banking/{Ebics/EbicsCollectionGateway,FinTs/FinTsCollectionGateway}.php`, `src/Core/Builder/GBIC/CustomerDirectDebitBuilder.php`, `src/Core/ScheduledTask/{CollectionTask,CollectionTaskHandler}.php`, `src/Administration/Controller/CollectionController.php` und `src/Resources/config/builder.xml`.

- [ ] `tests/Integration/CollectionTest.php` für A25–A28/A30 mit `testOnlyOneCollectionAcrossGateways`, `testPartialPaymentInvalidatesNotice`, `testUncertainOutcomeBlocksReplay` und `testCreditConfirmsCollection` erstellen. Erwartete Werte nach Teilzahlung `assertSame(6000, $newPlan->amountMinor)`, nach konkurrierenden Tasks `assertCount(1, $spy->directDebits)` und `assertSame([], $spy->transfers)`.
- [ ] Filter `CollectionTest` rot ausführen.
- [ ] `CollectionPlanner::plan(string $targetId): ?string` prüft Live-Transaktion, Zugang, EUR, Mandat, Limit und Restbetrag. Fälligkeit, Vorabinformation und Referenzen je Planversion speichern. Checkout, Widerruf, Zahlungsartwechsel und neue Eingänge einbeziehen. Einmalmandat nicht mehrfach reservieren.
- [ ] `CollectionSubmitter::submit(string $collectionId): void` ausschließlich aus `moorl_ebics.collect` aufrufen. Unter Sperre neu prüfen und `ready → submitting` reservieren. Bei veränderter Deckung vor Versand den Plan verwerfen. Nach Commit `CollectionGateway::submit(DirectDebit $order): SubmissionResult` am festgelegten Zugang aufrufen. Keine Übergabe roher Bankaufträge.
- [ ] Im EBICS-Adapter nur SDD/`pain.008` auf Basis des gespeicherten Mandats, Betrags, Datums und stabiler IDs erzeugen. XSD und BTF-Profil prüfen. FinTS mit bankseitig unterstützter Lastschriftaktion und `resume(string $collectionId, AuthResponse $response): SubmissionResult` getrennt vom Lesezugang umsetzen. Fehlende Berechtigung vor Einreichung melden.
- [ ] `CollectionMatcher::match(string $entryId): MatchDecision` vor allgemeiner Gutschriftsuche aufrufen. Eindeutige Gutschrift mit Einzugs-ID im gemeinsamen Buchungsdienst verbuchen. Erst dann Statusprojektion. Unklare Antwort sperrt Neuversand. Ablehnungen und Rückgaben erzeugen Klärfälle.
- [ ] Filter grün für zulässige Lastschriften, parallele Worker, Teil- und Vollzahlung, Timeout, Rückgabe und nicht unterstützte Profile. `BankBoundaryTest` bleibt grün.
- [ ] Commit `Retain mandate-based SEPA collection with duplicate submission protection`.

### Task 8: Vorschläge, Ausgänge und Lastschriftrückgaben

**Dateien** · `src/Core/Reconciliation/{RepaymentService,DebitMatcher,ReturnDetector}.php`, `src/Administration/Controller/RepaymentController.php`.

- [ ] `tests/Integration/DebitMatchingTest.php` für A10–A14/A23 schreiben. `testSurplusIsNotPurchaseRefund` erwartet genau 1000 Vorschlag, danach 0 Rest, `paid`. `testReturnPrecedesExcludedIban` prüft 10000 Hauptbetrag, 300 Gebühr und offenen Fall.
- [ ] Filter `DebitMatchingTest` rot ausführen.
- [ ] `RepaymentService::suggestSurplus(string $allocationId): ?string` und `suggestPurchaseRefund(RefundExpectation $request): string` mit Reservierungen und eindeutiger Referenz. Vermerke bleiben saldoneutral.
- [ ] `ReturnDetector::classify(string $entryId): ReturnDecision` vor `DebitMatcher::match(string $entryId): MatchDecision` ausführen. Nur sichere Einzelzuordnung über den gemeinsamen Buchungsdienst. Akute Rücklastschriftfälle bis zur manuellen Klärung offen lassen. Erneute Suche bei nachgeliefertem Original oder Vorschlag.
- [ ] Filter grün einschließlich Teilausgleich, fehlender Referenz, Doppelimport und überhöhtem Ausgang.
- [ ] Commit `Reconcile manual repayments and flag direct debit returns`.

### Task 9: Regeln und Fristlauf

**Dateien** · `src/Core/Reconciliation/{RelevanceService,RuleRepository}.php`, `src/Core/ScheduledTask/{RelevanceTask,RelevanceTaskHandler}.php`, `src/Resources/config/config.xml`, `src/Administration/Controller/RuleController.php`.

- [ ] `tests/Integration/RelevanceTest.php` mit `testExactDeadlineAndProtectedCases` für A14/A16/A17 anlegen. Gefrorene Uhr, N = 0 sowie eine Sekunde vor und exakt bei 30 Tagen. Vorhandenes Ziel, Rückgabe und Prüfvorbehalt müssen geschützt sein.
- [ ] Filter `RelevanceTest` rot ausführen.
- [ ] `RelevanceService::evaluate(string $entryId, DateTimeImmutable $now): Decision` nach Matching ausführen. Normalisierte IBANs validieren, Vorschau für Regeländerungen, manuelle Klassifizierung, begründete Wiederöffnung mit Sperre und täglichen Fristlauf umsetzen.
- [ ] Filter grün. Gleichzeitig eingehende Zuordnung verhindert nachträgliche Ausblendung.
- [ ] Commit `Classify unrelated entries without deleting history`.


### Task 10: Shopware-Status und Flow Builder

**Dateien** · `src/Core/Reconciliation/StatusProjector.php`, `src/Core/Message/{OutboxHandler,ReconciliationMessage}.php`, `src/Core/Event/BusinessEventCollectorSubscriber.php`, `src/Core/Event/ReconciliationEvent.php`, `src/Data/content/{flow,mail_template,mail_template_type}.json` und `src/Data/mail-templates/`.

- [ ] `tests/Integration/StatusProjectorTest.php` für A09–A13/A19/A23 schreiben. `testRetryAfterTransition` erwartet `assertSame(1, $paidTransitions)`. Gesperrte Transition hinterlässt genau einen offenen Fall.
- [ ] Filter `StatusProjectorTest` rot ausführen.
- [ ] `StatusProjector::project(string $targetId, int $revision, Context $context): void` mit `getAvailableTransitions` und den im Konzept angegebenen Methoden umsetzen. Geschützte Rücklastschrift, Fremdänderung und reinen Überschussausgleich gesondert behandeln. Keine direkten Schreibzugriffe auf den Core-Status.
- [ ] `OutboxHandler::__invoke(ReconciliationMessage $message): void` mit stabilen Ereignis-IDs, Retry und Sperre pro Ziel implementieren. Persistierte Daten verwenden. `mandate.granted` und `mandate.revoked` sowie die internen Vorlagen mit den neuen Ereignisverträgen verbinden.
- [ ] Filter grün, einschließlich Wiederanlauf vor und nach Core-Transition. Keine Mails durch Installation oder erneute Aktivierung.
- [ ] Commit `Project transaction states and publish reconciliation events`.

### Task 11: Admin-Arbeitsplatz und API-Rechte

**Dateien** · `A/main.js`, `A/module/moorl-ebics-{account,connection,reconciliation}/index.js`, `A/component/moorl-ebics-{dashboard,review,statistics,assignment,collection,repayment,auth,iban-rules}/` mit `index.js` und `index.html.twig`, `A/extension/{sw-order,sw-customer}/`, `A/snippet/{de-DE,en-GB}.json`, `A/acl/index.js`, `src/Administration/Controller/{ReportController,CaseController}.php`, `src/Core/Reporting/ReportQuery.php`.

- [ ] `tests/Integration/AdminAccessTest.php` und `tests/Administration/bank-reconciliation.spec.js` für A10/A13/A16/A18/A20/A22/A27 anlegen. `testWritePathsRequirePrivileges` prüft HTTP 403, 409 und 422 mit passenden Nutzlasten. `it('keeps unsaved account on general and hides unauthorized statistics')` und `it('requires explicit proof before immutable assignment')` prüfen den FormBuilder.
- [ ] Filter `AdminAccessTest` sowie im künftigen Admin-Testpaket unter `src/Resources/app/administration/` zunächst `npm run test:unit -- --runInBand` ausführen. `package.json` und `jest.config.js` dafür auf Basis der Shopware-Admin-Testkonfiguration mit Tests unter `tests/Administration` anlegen.
- [ ] `ReportQuery::dashboard(ReportFilter $filter, Context $context): DashboardView` und `statistics(ReportFilter $filter, Context $context): StatisticsView` mit aggregierten SQL-Abfragen und identischen Filtern für Detailtabellen erstellen. Betrag und Datum je Währung, paginierte Kandidaten und maskierte Gegenparteien.
- [ ] Rollen und serverseitige Berechtigungen nach Abschnitt 7 registrieren. Befehle mit Version und Anforderungs-ID, GET nur lesend. Zugriffsprüfung für Konfiguration, Umsätze, Bankdetails, FinTS-Fortsetzung und Statistik auch direkt über HTTP testen. `collection_read` und `collection_authorize` von der Umsatzabfrage trennen. Im Tab „Lastschriften“ Bankfreigabe, Fälligkeit und Auszugsnachweis anzeigen.
- [ ] Konten und Zugänge mit Foundation registrieren. `customTabs` aus Abschnitt 6 mit `allowCreate: false` und `privilege` übernehmen. Gemeinsam genutzte Komponenten im globalen Modul ohne `item` und am Konto mit `item.id` betreiben. Altmodule und Schlüsselzwang der Bankliste ablösen.
- [ ] Admin- und PHP-Tests grün. In der Buildumgebung vom Shopware-Root `bash bin/build-administration.sh` und `bash bin/build-storefront.sh` ausführen. Desktop, schmale Fenster, Tastatur, beide Sprachen, Rückkehr zur gefilterten Liste und Link von der Bestellung prüfen.
- [ ] Commit `Build the Foundation administration for bank reconciliation`.

### Task 12: Neuinstallation und Freigabe

**Dateien** · `tests/Integration/FreshInstallTest.php`, `src/MoorlEbics.php`, `src/Data/Data.php`, `.shopware-extension.yml`, `docs/{manual,manual.en,store,store.en}.tpl.md` und `CODEX.md`.

- [ ] `FreshInstallTest` für A01/A02/A24/A29 mit `testEmptySetup`, `testActivationPreservesBindings` und `testFirstStatementCannotCreateCollections` anlegen. Eine Testinstallation ohne frühere Plugin-Version mit vorhandenen Shopware-Bestellungen verwenden. Nach Installation `assertCount(0, $configuredAccounts)` und nach dem ersten simulierten Kontoabruf ohne gültige Mandate `assertSame([], $spy->directDebits)` prüfen.
- [ ] Filter `FreshInstallTest` ausführen. Fehlerhafte Vorbelegung, doppelte Vorlagen oder eine unerwartete Einreichung müssen den Test fehlschlagen lassen.
- [ ] Auslieferungspaket auf genau eine Basismigration im Standardverzeichnis und ausschließlich die 20 Tabellen aus A–D prüfen. Bei erstmaliger Aktivierung die Einrichtung anzeigen. Datenerhalt bei erneuter Aktivierung und Wiederinstallation derselben Version sicherstellen.
- [ ] Filter und anschließend `php ../../../vendor/bin/phpunit -c phpunit.xml.dist` ohne Filter grün. Im ausgelieferten Paket beide Protokolle unabhängig testen. Versionsgrenzen und geladene Bibliotheken gegen den realen Composer-Stand prüfen.
- [ ] Store- und Hilfetexte auf die Neuinstallation von 2.7.0 ausrichten. Keine Aktualisierung früherer Plugin-Versionen anbieten. Einrichtung, automatischen SEPA-Einzug, Vorabinformation, manuelle Rückzahlung, Zuordnungssperre und FinTS-Interaktion dokumentieren.
- [ ] Commit `Verify and document fresh installation of MoorlEbics 2.7.0`.

## Abschluss der späteren Implementierung

Die Freigabe setzt einen Abgleich des [Prüfkatalogs](../../konzept-2.7.0/Datenmodell.md#prüfkatalog) gegen die Testergebnisse voraus. Zusätzlich pro unterstütztem Bankprofil mindestens einen autorisierten, rein lesenden Vergleich mit einem Referenzauszug protokollieren. Beträge, Anzahl gebuchter Einzelposten, Duplikate und offene Klärfälle mit der Bankansicht abstimmen. Die Lastschrifteinreichung separat gegen ein geeignetes Banktestsystem prüfen. Einzugsfreigabe und Kontoabruf für jeden Zahlungsweg unabhängig aktivieren. Keine echten Kundenbelastungen zu Testzwecken.
