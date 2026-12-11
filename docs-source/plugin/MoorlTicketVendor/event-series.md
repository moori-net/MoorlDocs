# Veranstaltungsserien

Eine Serie bündelt gemeinsame Inhalte mehrerer Veranstaltungen. Die Zuordnung ist optional: Einzelevents funktionieren weiterhin wie bisher.

## Serie und Termine verwalten

Unter **Kataloge → Veranstaltungsserien** eine Hauptveranstaltung anlegen und Texte, Medien, Veröffentlichung, SEO und CMS-Layout pflegen. Der Tab **Termine** zeigt die Veranstaltungen im normalen Entity-Grid. Über **Vorhandene Veranstaltung zuordnen** in der oberen Aktionsleiste wird eine Veranstaltung im Modal ausgewählt und ausdrücklich zugeordnet. **Termine generieren** öffnet dort den Generator als eigenes Modal. Eine neue einzelne Veranstaltung zunächst speichern und danach zuordnen.

Zugeordnete Veranstaltungen zeigen ihre eigenen Inhalte. Wenn ein Feld am Termin leer ist, verwendet die Storefront den entsprechenden Wert der Serie. Das gilt für Name, Einleitung, Beschreibung, Suchbegriffe, Flyer, Banner, Bannerfarbe und SEO-Metadaten. Die Suche berücksichtigt die angezeigten Texte und den Seriennamen. Die SEO-URLs der Termine verwenden die gespeicherten Veranstaltungsdaten. Im Admin lassen sich die eigenen Texte, Bilder und Metadaten der Veranstaltung bearbeiten. Listen und Auswahlfelder zeigen die eigenen Werte. Das optionale Feld **Veranstaltungsserie** steuert die Zuordnung. Datum, Zeitzone, Ort, Ortsbeschreibung, Preise, Tickettypen, Tickettyptexte, Kontingente, Programm und Gästelistenregeln werden am Termin gepflegt.

Beim Abtrennen übernimmt die Veranstaltung die aktuell angezeigten Serienwerte in ihre leeren Felder. Das gilt auch für Übersetzungen und Medienreferenzen. Danach ist sie ein unabhängig bearbeitbares Einzelevent. Ein Wechsel der Serie ist eine ausdrückliche Zuordnungsaktion. Eine Serie mit zugeordneten Veranstaltungen lässt sich nicht löschen.

## Veröffentlichung

Ein Termin wird nur öffentlich angezeigt und verkauft, wenn seine eigenen Freigaben und die Freigaben der Serie erfüllt sind. Das Deaktivieren der Serie verändert die gespeicherten Aktiv-Schalter der Termine nicht. Nach der Reaktivierung gelten die individuellen Freigaben erneut. Bestehende Tickets bleiben abrufbar und gemäß den bisherigen Regeln einlösbar.

Die Option **Gelistet** steuert die Auffindbarkeit in dynamischen Serienlisten und der Suche. Die statische Übersicht zeigt alle veröffentlichten Serien, auch wenn sie gerade keine kommenden Termine haben. Ein direkter Aufruf einer solchen Serie zeigt eine leere Terminübersicht. Zum Ausblenden aus der statischen Übersicht die Serie deaktivieren.

## Termine generieren

Die Serie speichern und oben **Termine generieren** öffnen. Im Modal einen gespeicherten Mustertermin auswählen. Neue Termine übernehmen dessen gepflegte Inhalte, Zeitzone, Ort, operative Einstellungen und Tickettypen. Für leere Inhaltsfelder gelten die Standardwerte der Zielserie. Nach erfolgreicher Generierung schließt sich das Modal und die Terminliste wird aktualisiert; ungespeicherte Änderungen an der Serie bleiben erhalten.

1. Lokalen Beginn festlegen.
2. **Intervall in Tagen** wählen, beispielsweise alle 3 oder 14 Tage, oder **Wochentage**, beispielsweise Montag und Donnerstag jeder Woche.
3. Anzahl der Termine oder letztes Datum einschließlich festlegen.
4. Aktiv oder inaktiv anlegen auswählen. Die Wahl gilt für neue Termine und ihre neuen Tickettypen. Eine deaktivierte Serie wird dadurch nicht aktiviert.
5. Vorschau prüfen und die Termine anlegen.

Die Vorschau ist auf 250 Termine und bei einem Enddatum auf fünf Jahre begrenzt. Alle Termine behalten die lokale Uhrzeit ihrer Vorlage; Sommerzeitwechsel werden berücksichtigt. Nicht existierende oder doppeldeutige lokale Uhrzeiten werden abgewiesen. Eine monatliche Wiederholung ist nicht vorgesehen.

Tickets, Bestellungen, Kunden, Einlösungen, Anmeldungen, Verkaufszähler, Bühnen, Auftritte und geheime Gästelistenlinks werden nicht kopiert. Neue Gästelisten sind zunächst deaktiviert. Bereits erzeugte Slots werden bei Wiederholung übersprungen; vorhandene Termine und deren Aktivierung werden nicht nachträglich geändert. Nach Änderung der Eingaben oder der Vorlage ist eine neue Vorschau erforderlich.

## CMS und Suche

Serien besitzen eine eigene Detailroute `/moorl-tv/series/{seriesId}` und eigene SEO-URLs. Ein eigenes Serienlayout kann am Datensatz ausgewählt werden; ansonsten greift die Plugin-Konfiguration **Standard-CMS-Seite für Seriendetails** und danach das mitgelieferte Layout. Die Layouts der einzelnen Veranstaltungen bleiben separat.

Die Erlebniswelten bieten **Seriendetail**, **Serienlisting** und **statisches Serienlisting**. Für Termine auf einer Seriendetailseite wird das statische Veranstaltungslisting verwendet. Es erkennt die aktuelle Serie aus dem CMS-Kontext und zeigt ihre verfügbaren Termine auf einer Seite. In bereits gespeicherten Serienlayouts ist das frühere Terminelement durch das statische Veranstaltungslisting zu ersetzen. Die Suche und Suchvorschläge haben eigene Schalter und Limits in der Plugin-Konfiguration; Foundations erweiterte Suche muss aktiv sein.

Die mitgelieferte Erlebniswelt **Ticket Vendor - Event series** enthält ein statisches Serienlisting ohne Konfiguration. Sie zeigt alle veröffentlichten Serien alphabetisch auf einer Seite. Bereits importierte Standardvorlagen können über das vorhandene Foundation-Datenpaket `cms-page` aktualisiert werden.

Redaktionelle Benutzer benötigen zusätzlich die passenden Serienrechte. Der Scanner benötigt weiterhin nur seine bisherigen Scan-/Eventleserechte und sucht Veranstaltungen über eine begrenzte Projektion. Tickets gelten ausschließlich für ihren konkreten Termin.

## Upgrade und Demodaten

Die neue additive `Migration1793871339EventSeries` läuft nach `Migration1793194127Initial`. Die Initialmigration bleibt unverändert. Bestehende Veranstaltungen behalten IDs, Inhalte, URLs, Ticketbezüge und `seriesId = NULL`; es erfolgt keine automatische Gruppierung. Das Update erfolgt über den regulären Shopware-Plugin-Updateprozess. Danach Administration neu bauen und Assets/Cache über den bestehenden Deploymentablauf aktualisieren.

Die Foundation-Demodaten enthalten die Serie **Creative Evenings** mit Terminen in Berlin und Hamburg und jeweils einem Tickettyp. Die Kategorie **Veranstaltungsserien** verwendet die gesperrte Standardvorlage **Ticket Vendor - Event series**. Darin verlinkt das statische Serienlisting auf die veröffentlichten Serien.

Die Serie und ihre Übersicht gehören zum Foundation-Demopaket **standard**. Selbst ergänzte Unterkategorien und anderweitig verwendete Übersichtslayouts bleiben bei dessen Entfernung erhalten.
