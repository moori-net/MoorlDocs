---
description: "Zeige Händler, Filialen und Partner in Shopware an. Besucher finden Standorte in einer durchsuchbaren Liste und auf einer interaktiven Karte."
tags:
  - Händlersuche
  - Filialsuche
  - Standortverzeichnis
  - OpenStreetMap
  - Erlebniswelten
  - Shopware 6.7
---

# Händlersuche | Basis Version

Veröffentliche ein Verzeichnis deiner Händler, Filialen oder Partner in Shopware. Besucher können Standorte in ihrer Nähe suchen, die Ergebnisse auf der Karte sehen und eine Seite mit Adresse, Öffnungszeiten und Kontaktmöglichkeiten für den jeweiligen Standort öffnen.

![Händlersuche mit Filtern, Ergebnisliste und Karte in der englischen Storefront.](images/storefront-listing.png)

## Plugin Demo

Zu diesem Plugin steht eine Storefront-Demo zum Testen bereit. Unter folgenden Link kann das Plugin getestet werden:

- [https://demo-sw67.moori.net/MoorlMerchantFinder](https://demo-sw67.moori.net/MoorlMerchantFinder)


## Plugin erwerben

Dieses Plugin kann im offiziellen **Shopware Community Store** erworben werden.

- [Shopware Community Store](https://store.shopware.com/de/search?search=MoorlMerchantFinder)


**Wichtiger Hinweis:** Sie benötigen das Foundation Plugin, welches Ihnen kostenlos zur Verfügung steht: [moori Foundation](../MoorlFoundation/index.md)


## Voraussetzungen und Einrichtung

Diese Version benötigt Shopware 6.7 mit Storefront und moori Foundation ab Version 1.7.116 innerhalb der 1.7-Reihe. Installiere und aktiviere Foundation vor der Händlersuche.

1. Öffne **Inhalte → Händlersuche** und lege einen Standort an. Gib den Namen und die Adresse ein, wähle das Shopware-Land und kontrolliere die Position auf der Karte. Schalte den Standort auf **Aktiv** und speichere.
2. Öffne **Inhalte → Erlebniswelten**. Wähle **Store Locator Listing A**, **Store Locator Listing B** oder **Store Locator Listing C** aus den mitgelieferten Layouts. Du kannst auch ein eigenes Layout mit Händlerliste und Filtern anlegen. Füge das Karten-Element von Foundation hinzu, um Marker anzuzeigen.
3. Weise das Layout einer aktiven Kategorie in der Storefront-Navigation zu. Stelle sicher, dass die Kategorie in jedem Verkaufskanal verfügbar ist, in dem du die Händlersuche veröffentlichen möchtest.
4. Öffne **Erweiterungen → Meine Erweiterungen**, rufe die Konfiguration der Händlersuche auf und wähle die Kategorie unter **Hauptseite mit Händlersuche** aus. Das Suchformular und Links zurück zur Übersicht verwenden diese Einstellung.
5. Öffne die Kategorie in der jeweiligen Storefront. Suche nach einer Postleitzahl oder einem Ort, wähle einen Radius und öffne die Detailseite eines Ergebnisses. Wenn die Einwilligung für die Karte aktiv ist, gib die Karte in der Storefront frei.

### Mit Beispielstandorten testen

Öffne den Demo Assistenten aus der Standortübersicht oder unter **Einstellungen → Erweiterungen → Demo Assistent**. Wähle **MoorlMerchantFinder** und installiere das Paket **Standard** für eine Test-Storefront. Es legt 30 Beispielstandorte in Deutschland, Österreich und der Schweiz an, erstellt eine Kategorie **Händlersuche** mit einem Listenlayout und setzt sie als Hauptseite der Händlersuche. Das separate Benutzergruppen-Paket installiert eine Administrationsrolle zur Händlerpflege. [Demo Assistent von Foundation](../MoorlFoundation/demo-assistant.md)

## Standorte verwalten

In der Administration findest du eine Übersicht der Standortdatensätze. Öffne einen Eintrag zur Bearbeitung oder lege einen neuen an. Verwende pro Standort einen Datensatz, damit Adresse, Kartenposition und Öffnungszeiten separat gepflegt werden können.

![Übersicht der Standorte in der englischen Shopware-Administration.](images/admin-merchants.png)

| Feld oder Bereich | Was du einträgst |
| --- | --- |
| Allgemein und Inhalt | Öffentlicher Name, Kurzbeschreibung, Beschreibung und Logo oder Bild. Übersetzbare Felder pflegst du über die Sprachauswahl der Administration. |
| Adresse und Standort | Straße, Hausnummer, Postleitzahl, Ort und Land. Prüfe Breiten- und Längengrad anhand der Karte. Du kannst die Koordinaten direkt eintragen oder die automatische Standorterkennung anhand der Adresse aktivieren. |
| Kontakt und Öffnungszeiten | Telefonnummer, E-Mail, Website, Shop-Link, wöchentliche Öffnungszeiten und lokale Zeitzone. Website und Shop können auf unterschiedliche Ziele verweisen. |
| Sichtbarkeit | Schalte **Aktiv** ein, um den Standort freizugeben. Ohne zugewiesene Verkaufskanäle kommt der Standort für alle Verkaufskanäle infrage. Du kannst die Sichtbarkeit zusätzlich auf eine Kundengruppe oder zugewiesene Kunden beschränken. |
| Verknüpfungen und Kartenmarker | Weise Kategorien, Tags und Produkthersteller für die jeweiligen Filter zu. Setze einen individuellen Marker oder nutze die Standard- und Hervorhebungsmarker aus der Plugin-Konfiguration. |
| Layout und SEO | Weise ein Detailseitenlayout zu und pflege SEO-Titel, Beschreibung, Schlüsselwörter und URL in den benötigten Sprachen. |

![Ein Standortdatensatz in der englischen Shopware-Administration.](images/admin-merchant-detail.png)

Bei der automatischen Standorterkennung kann Foundation den Dienst OpenStreetMap Nominatim verwenden. Prüfe vor dem Veröffentlichen, ob die ermittelten Koordinaten zum Standort passen, etwa bei einer Filiale in einem Einkaufszentrum oder bei mehreren Eingängen.

## Händlerliste und Karte konfigurieren

Die mitgelieferten Layouts kombinieren Händlerliste, Filterbereich und Foundation-Karte. In den Erlebniswelten bestimmst du die Anordnung der Elemente und die Darstellung als Liste oder Raster. Verwende für ein durchsuchbares Verzeichnis die automatische Listenquelle. Im Listenelement kannst du die Datenquelle zusätzlich nach dem Feld **Typ** einschränken.

In der Plugin-Konfiguration steuerst du unter **Listing Optionen**, welche Filter die Storefront anbietet. Filter für Verknüpfungen benötigen passende Zuordnungen in den Standortdatensätzen.

![Filteroptionen für die Händlerliste in der englischen Plugin-Konfiguration.](images/admin-config.png)

| Option | Funktion |
| --- | --- |
| Radius | Besucher geben eine Postleitzahl oder einen Ort und einen Radius an. Sobald die Suche einen Ausgangspunkt ermittelt hat, zeigt die Liste Standorte innerhalb des Radius an. |
| Textsuche | Die Händlerliste erhält ein Suchfeld für Begriffe wie den Standortnamen. |
| Land | Besucher filtern nach Land. **Vorselektierte Länder** gelten, solange der Besucher kein Land auswählt. |
| Tags und Hersteller | Besucher grenzen die Ergebnisse anhand der Tags oder Hersteller ein, die den Standorten zugewiesen sind. |
| Kategorie | Du kannst nach Kategorien oder Unterkategorien der aktuellen Navigationskategorie filtern lassen oder Links zu Kategorieseiten anbieten. |

Unter **Händler Ergebnisse** legst du fest, welche Angaben auf den Standard-Ergebniskarten erscheinen. Dazu gehören Name, Logo, Adresse, Kurzbeschreibung, Öffnungszeiten, Links, Kontaktbuttons und Verknüpfungen. **Such Standort zeigen** kann Ausgangspunkt und Suchradius auf der Karte markieren. Unter **Marker Einstellungen** wählst du die Marker für reguläre und hervorgehobene Standorte. Die Marker selbst verwaltest du in Foundation.

In der Foundation-Konfiguration unter **Open Street Map** stellst du Kachel-URL, Kartenquellenangabe, Karteninteraktionen, Zoom, Einwilligung und Maßeinheit ein. Die Standardkacheln kommen von OpenStreetMap. [Kartenkonfiguration von Foundation](../MoorlFoundation/index.md#open-street-map)

### Radius und Sortierung

Suchradius und angezeigte Entfernungen beziehen sich auf die Luftlinie vom ermittelten Suchort zu den gespeicherten Standortkoordinaten. In Foundation kannst du für den jeweiligen Verkaufskanal unter **Maßeinheit** Kilometer (`km`), Meilen (`mi`) oder Seemeilen (`nm`) wählen. Der Suchradius und die Ergebnisanzeige verwenden dieselbe Einheit.

Sobald ein Suchort ermittelt wurde, erscheinen standardmäßig die nächstgelegenen Standorte zuerst. Bei gleicher Entfernung entscheidet die aufsteigende Standort-ID über die Reihenfolge, die dadurch auch beim Blättern stabil bleibt. Eine gültige, vom Besucher gewählte Sortierung hat Vorrang. Ohne ermittelten Suchort gilt die übliche Sortierung der Liste.

![Umkreissuche um Berlin mit zehn Meilen Radius und nach Entfernung sortierten Treffern.](images/storefront-radius-search.png)

## Detailseiten veröffentlichen

Lass **Händler Infoseiten aktivieren** in der Plugin-Konfiguration eingeschaltet. Der Schalter **CMS Page anzeigen** am Standort steuert den Link **Mehr** auf Standard-Ergebniskarten und in Karten-Pop-ups. Den Zugriff auf die Detailseite steuerst du über **Aktiv** und die Sichtbarkeitseinstellungen des Standorts.

Ein direkt zugewiesenes Layout hat Vorrang vor **Standard CMS für Händler Infoseite** in der Plugin-Konfiguration. Ist an beiden Stellen kein Layout gewählt, verwendet das Plugin **Store Locator Default**. Das mitgelieferte Layout zeigt Karte, Bild, Adresse, Öffnungszeiten, Kontaktangaben und Beschreibung. Passe das Layout in den **Erlebniswelten** an und verknüpfe die Elemente mit Standortfeldern. Im Element **Meta** können Kontaktlinks, Tags, Hersteller und ein Link zurück zur Übersicht erscheinen.

Shopware erzeugt die SEO-URL der Detailseite standardmäßig aus dem übersetzten Standortnamen. Du kannst am Standort eine eigene SEO-URL pro Sprache pflegen. Das allgemeine Muster änderst du in den Shopware-SEO-Einstellungen über die Vorlage **Händler Detail Seite**.

![Veröffentlichte Standortseite mit Karte und Standortinformationen in der englischen Storefront.](images/storefront-merchant-detail.png)

## Suchformular, Shop-Suche und Produkte

- Platziere das CMS-Suchformular in einer weiteren Erlebniswelt, etwa auf der Startseite. Es leitet die eingegebene Postleitzahl oder den Ort an die **Hauptseite mit Händlersuche** weiter. Aktiviere dort den Radiusfilter, damit die Standortsuche ausgewertet wird.
- Unter **Erweiterte Suche** stellst du Händler in Suchergebnissen und Suchvorschlägen der Shop-Suche separat ein und begrenzt die jeweilige Anzahl. Über die zusätzliche Konfiguration für Suchergebnisse und Suchvorschläge kannst du deren Darstellung anpassen. [Erweiterte Suche in Foundation](../MoorlFoundation/advanced-search.md)
- Produkte verknüpfst du über den Tab **Händlersuche** am Produkt oder über die Bestandszuordnungen am Standort. Der **Händlerfilter für Produktlisten** unter **Listing Optionen** nutzt diese Zuordnungen. Der **„In der Nähe“ Filter für Produktlisten** berücksichtigt zusätzlich einen Suchort und Radius.

## Standorte importieren und exportieren

Wähle im Shopware-Modul Import/Export das Profil **[moori] Store Locator**. Exportiere einen bestehenden Datensatz als CSV-Vorlage und ergänze die benötigten Standortdaten. Prüfe bei Aktualisierungen die IDs und kontrolliere vor dem vollständigen Import die Länder und Koordinaten. Teste den Import mit einer kleinen Datei und überprüfe die Einträge in der Administration und Storefront.

## Optionale Erweiterungen

Mit dem separaten Add-on **Händlersuche | Händler auswählen Add-On** (`MoorlMerchantPicker`) können Kunden einen Händler in ihrer Nähe auswählen. Der gewählte Händler kann bei einer Bestellung per E-Mail informiert werden. Der Bereich **Händlerauswahl** im Basis-Plugin liefert dafür Einstellungen wie Ergebnislimit, Suchradius, Land, Tags und Layout.

Die automatische Übersetzung ausgewählter Standortfelder setzt Foundation Premium voraus. Manuelle Übersetzungen pflegst du über die Sprachauswahl am Standort. [Premium-Funktionen von Foundation](../MoorlFoundation/features-premium.md)

## Fehlerbehebung

| Was du siehst | Was du prüfen kannst |
| --- | --- |
| Die Übersicht erscheint, aber ein Standort fehlt | Prüfe **Aktiv**, die Zuweisung zum Verkaufskanal, Kundeneinschränkungen und die Filter der Listenquelle. |
| Die Liste funktioniert, aber die Karte fehlt oder bleibt leer | Prüfe das Kartenelement im Layout, eine gegebenenfalls erforderliche Einwilligung im Browser, die Einstellungen des Kartenanbieters und die Koordinaten der sichtbaren Standorte. |
| Die Suche nach einer Postleitzahl oder einem Ort liefert keine Treffer | Prüfe den Länderfilter, den ermittelten Ausgangspunkt, die Maßeinheit und die Standortkoordinaten. Vergrößere den Radius, um nach weiter entfernten Treffern zu suchen. |
| Einem Standort fehlt der Link **Mehr** | Prüfe **Händler Infoseiten aktivieren**, den Standort-Schalter **CMS Page anzeigen** und die Darstellung der Ergebniskarte. |
