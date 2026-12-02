---
description: "Bietet dem Kunden die Möglichkeit, seinen Login für eine festgelegte Dauer zu speichern. Dadurch muss der Kunde nicht immer wieder seine Zugangsdaten eingeben."
tags:
  - Login merken
  - Kundenkonto
  - Storefront
  - Shopware 6.7
---

# Login merken

Bietet dem Kunden die Möglichkeit, seinen Login für eine festgelegte Dauer zu speichern. Dadurch muss der Kunde nicht immer wieder seine Zugangsdaten eingeben.

Beim Anmelden im Kundenkonto können Kundinnen und Kunden **Eingeloggt bleiben** auswählen. Der Shop kann sie bei einem späteren Besuch automatisch anmelden, solange die gespeicherte Anmeldung gültig ist. Gespeicherte Anmeldungen lassen sich im Kundenkonto einsehen und für einzelne Browser widerrufen.

**Wichtiger Hinweis:** Sie benötigen das Foundation Plugin, welches Ihnen kostenlos zur Verfügung steht: [moori Foundation](../MoorlFoundation/index.md)


## Plugin erwerben

Dieses Plugin kann im offiziellen **Shopware Community Store** erworben werden.

- [Shopware Community Store](https://store.shopware.com/de/search?search=MoorlCustomerSession)


## Installation und Konfiguration

Die Erweiterung benötigt Shopware **6.7** und Foundation aus der Reihe **1.7**. [MoorlFoundation](../MoorlFoundation/index.md)

1. Installiere und aktiviere **Foundation**, falls sie noch fehlt.
2. Installiere und aktiviere **Login merken** unter **Erweiterungen → Meine Erweiterungen**.
3. Öffne im Menü der Erweiterung **Konfiguration**.
4. Wähle **Alle Verkaufskanäle** oder einen einzelnen Verkaufskanal. Prüfe **Aktiv**, die Gültigkeitsdauer und die Cookie-Kategorie.
5. Speichere und öffne die Anmeldeseite des Verkaufskanals in einem privaten Browserfenster. So kannst du die Anzeige ohne eine vorhandene Anmeldung oder Cookie-Auswahl prüfen.

In der Shopware-Konfiguration setzt **Alle Verkaufskanäle** die allgemeinen Werte. Einzelne Verkaufskanäle können die geerbten Werte überschreiben. Der Cookie-Anbieter liest die Cookie-Kategorie global. Stelle daher den **Typ des Cookies** unter **Alle Verkaufskanäle** ein. Auch die Frist der automatischen Bereinigung gilt global.

![Shopware-Administration mit den allgemeinen Einstellungen von Remember login](images/remember-login-admin-configuration.png)

*Die Screenshots zeigen die englische Shopware-Oberfläche. Die deutschen Feldnamen stehen in den Tabellen dieser Anleitung.*

### Allgemeine Einstellungen

| Einstellung | Standard | Wirkung |
| --- | --- | --- |
| Aktiv | An | Schaltet die Funktion für den Verkaufskanal ein. |
| Maximale Gültigkeit der Sitzung (Tage) | 7 | Legt die Dauer einer neu gespeicherten Anmeldung fest. **0** verwendet den Standard von 7 Tagen. |
| Sitzung automatisch verlängern | An | Setzt das Ablaufdatum nach erfolgreichem Auto-Login erneut auf die eingestellte Dauer. Ist die Option aus, übernimmt der Browser das bisherige Ablaufdatum. |
| Überprüfung des User-Agents | An | Verlangt beim Auto-Login eine Übereinstimmung der gespeicherten Browserkennung. Ein Browser-Update kann eine neue Anmeldung mit Passwort erforderlich machen. |
| Überprüfung der IP-Adresse | 50 % | Legt fest, wie ähnlich sich die gespeicherte und aktuelle IP-Adresse als Zeichenketten sein müssen. **Deaktiviert** schaltet die Prüfung aus. **100 %** verlangt vollständige Übereinstimmung. |
| Abgelaufene oder beendete Sitzungen löschen nach … (Tage) | 7 | Legt fest, wie lange abgelaufene oder widerrufene Einträge in der Datenbank bleiben. **0** verwendet den Standard von 7 Tagen. |
| Typ des Cookies | Optional (Komfortfunktion) | Ordnet die Funktion den Komfortfunktionen oder den essenziellen Cookies zu. |

### Problemlösungen

| Einstellung | Standard | Wirkung |
| --- | --- | --- |
| Weiterleitung nach automatischen Login deaktivieren | Aus | Bei aktivierter Option entfällt der zusätzliche Seitenaufruf nach dem Auto-Login. Wechsle zur nächsten Seite oder lade die aktuelle Seite neu, falls die bereits gerenderte Seite noch den Gastzustand zeigt. |
| Zeitverzögerung für Weiterleitungen (Sekunden) | 3 | Legt die serverseitige Wartezeit vor dem zusätzlichen Seitenaufruf fest, solange die Weiterleitung aktiv ist. |

![Shopware-Administration mit Cookie-Kategorie, Bereinigungsfrist und Einstellungen für die Weiterleitung](images/remember-login-admin-troubleshooting.png)

## Im Storefront angemeldet bleiben

1. Öffne im Shop **Mein Konto** und gehe zur Anmeldung.
2. Bei **Optional (Komfortfunktion)** erlaube die Cookie-Funktion **Eingeloggt bleiben**. Dafür kannst du den Hinweis auf der Anmeldeseite oder Shopwares Cookie-Einstellungen verwenden.
3. Gib deine Zugangsdaten ein und kreuze **Eingeloggt bleiben** an.
4. Melde dich an. Bei einem regulären Login mit ausgewählter Checkbox speichert das Plugin die Anmeldung für den aktuellen Browser.

![Storefront-Anmeldeseite mit dem Hinweis zur Freigabe der Komfortfunktion](images/remember-login-storefront-consent.png)

Ist die Kategorie **Essenziell (technisch erforderlich)** eingestellt, ist die Checkbox ohne separate Freigabe der Komfortfunktion sichtbar. In beiden Kategorien wählt der Kunde selbst, ob der Browser die Anmeldung speichern soll. Bei Auswahl wird das Remember-Me-Cookie nach dem erfolgreichen Login gesetzt.

![Storefront-Anmeldeseite mit der sichtbaren Option Remember my login](images/remember-login-storefront-login.png)

### Automatischer Login und Ablaufdatum

Wenn die reguläre Shopware-Sitzung abgelaufen ist, kann der Browser beim nächsten Besuch mit einer gültigen gespeicherten Anmeldung automatisch wieder angemeldet werden. Shopware überprüft dabei das Kundenkonto. Das Plugin prüft zusätzlich Token, Ablaufdatum und die aktivierten Browser- und IP-Einstellungen.

Nach erfolgreichem Auto-Login erhält der Browser einen neuen Token. Der bisherige Token verliert seine Gültigkeit. **Sitzung automatisch verlängern** bestimmt unabhängig davon, ob sich das Ablaufdatum verschiebt. Bei 7 Tagen verlängert ein erfolgreicher Auto-Login die Anmeldung bei eingeschalteter Option um bis zu 7 Tage ab diesem Login. Bei ausgeschalteter Option gilt das bisherige Ablaufdatum weiter.

Das Cookie gilt für den Browser, in dem die Anmeldung gespeichert wurde. Andere Browserprofile oder Geräte können über ihren eigenen Login separat gespeichert werden.

## Gespeicherte Anmeldungen verwalten

Öffne **Mein Konto → Übersicht → Meine Sitzungen** und klappe die Liste auf. Die Übersicht enthält bis zu 20 gespeicherte Anmeldungen, sortiert nach Ablaufdatum. An den Einträgen siehst du die Browserkennung, die IP-Adresse und das Gültigkeitsdatum.

- **Abmelden** beendet die reguläre Anmeldung im aktuellen Browser und widerruft den zugehörigen gültigen Remember-Me-Token.
- **Entfernen** widerruft den gespeicherten Auto-Login für die ausgewählte andere Sitzung deines Kundenkontos. Eine dort bereits laufende reguläre Shopware-Sitzung folgt weiterhin Shopwares eigener Sitzungsverwaltung.
- Inaktive Einträge sind als **Abgelaufen** gekennzeichnet. Die Bereinigung entfernt sie nach der eingestellten Frist.

![Kontoübersicht mit aktuellen und weiteren gespeicherten Anmeldungen und ihren verfügbaren Aktionen](images/remember-login-storefront-sessions.png)

## Passwort ändern oder zurücksetzen

### Passwort im Kundenprofil ändern

Im Kundenprofil ist **Alle gespeicherten Anmeldungen widerrufen** standardmäßig angekreuzt. Nach einer erfolgreichen Passwortänderung werden damit alle gespeicherten Remember-Me-Anmeldungen des Kontos widerrufen. Entferne das Häkchen vor dem Speichern, wenn die gespeicherten Anmeldungen gültig bleiben sollen.

![Kundenprofil mit der standardmäßig angekreuzten Option zum Widerruf aller gespeicherten Anmeldungen](images/remember-login-storefront-password-change.png)

### Passwort über einen Wiederherstellungslink zurücksetzen

Im Formular des Wiederherstellungslinks ist **Gespeicherte Anmeldungen auf anderen Geräten widerrufen** standardmäßig angekreuzt. Nach erfolgreichem Zurücksetzen nimmt das Plugin die gespeicherte Anmeldung des aktuellen Browsers aus, wenn dessen Remember-Me-Cookie zu diesem Kundenkonto passt. Kann der Browser keine eigene gespeicherte Anmeldung für das Konto nachweisen, werden bei gesetztem Häkchen alle gespeicherten Anmeldungen des Kontos widerrufen. Durch Abwählen bleiben die gespeicherten Anmeldungen gültig.

![Passwort-Reset mit der Option zum Widerruf gespeicherter Anmeldungen auf anderen Geräten](images/remember-login-storefront-password-reset.png)

Bei einer Kontodeaktivierung werden die gespeicherten Anmeldungen dieses Kontos widerrufen. Damit bleiben diese Tokens auch nach einer späteren Reaktivierung gesperrt. Passwortänderungen in der Administration widerrufen gespeicherte Anmeldungen ebenfalls. Die regulären Shopware-Sitzungen werden von Shopware selbst verwaltet.

## Cookies und Betrieb

| Cookie | Zweck |
| --- | --- |
| `moorl-customer-session` | Speichert die Freigabe der Komfortfunktion und steuert in der optionalen Kategorie, wann die Checkbox sichtbar wird. |
| `moorl-customer-session-token` | Speichert nach erfolgreichem Login mit ausgewählter Checkbox den Token für die automatische Anmeldung. |

Das Plugin verwendet im Browser einen zufällig erzeugten Login-Token. In der Datenbank liegt sein SHA-256-Hash zusammen mit Kundenbezug, Browserkennung, IP-Adresse und Ablaufdatum. Das Token-Cookie verwendet **HttpOnly** und **SameSite=Lax**. Wenn Shopware die Anfrage als HTTPS erkennt, trägt es außerdem **Secure**. Nutze HTTPS für den produktiven Storefront und prüfe hinter einem Reverse Proxy, ob Shopware die Anfrage als sicher erkennt.

Die Lebensdauer der gespeicherten Anmeldung und die Löschfrist für Einträge sind zwei getrennte Einstellungen. Sobald ein Eintrag abgelaufen oder widerrufen ist, kann er für einen Auto-Login nicht mehr verwendet werden. Die spätere Bereinigung entfernt den Datensatz physisch.

Der technische Erweiterungsname lautet `MoorlCustomerSession`, der Composer-Paketname `moorl/customer-session`. Beim Aktualisieren übernehmen die mitgelieferten Migrationen vorhandene Tokens als Hash und widerrufen die gespeicherten Anmeldungen bereits deaktivierter Kundenkonten.

Der Scheduled Task `moorl_customer_session.clean_up` ist standardmäßig alle 10 Minuten vorgesehen. Für die automatische Ausführung müssen der Shopware-Scheduler und die Verarbeitung der Task-Nachrichten laufen. Die manuelle Bereinigung ist aus dem Shopware-Projekt verfügbar.

```bash
php bin/console moorl-customer-session:clean-up
```

## Häufige Fragen

| Was fällt auf? | Was solltest du prüfen? |
| --- | --- |
| **Eingeloggt bleiben** fehlt. | Prüfe **Aktiv** im aktuellen Verkaufskanal und die Freigabe der Komfortfunktion. Bei einem angepassten Theme muss auch der Shopware-Login-Block mit der Checkbox und das Storefront-JavaScript geladen werden. |
| Der Browser verlangt erneut das Passwort. | Prüfe das Ablaufdatum, die Cookie-Speicherung, einen möglichen Widerruf und Änderungen an Browserkennung oder IP-Adresse. Auch ein deaktiviertes Kundenkonto verhindert den Auto-Login. |
| Ein Gerät zeigt noch „angemeldet“, obwohl seine gespeicherte Anmeldung entfernt wurde. | Der Widerruf verhindert den nächsten Auto-Login. Die bereits gestartete Shopware-Sitzung folgt ihrem regulären Ablauf. |
| Abgelaufene Einträge bleiben in **Meine Sitzungen** sichtbar. | Prüfe die globale Löschfrist und ob der Scheduled Task verarbeitet wird. |
| Nach dem Auto-Login erscheint die vorherige Gastansicht. | Prüfe die Einstellung für die zusätzliche Weiterleitung. Wenn sie deaktiviert ist, öffne eine weitere Seite oder lade die aktuelle neu. |
