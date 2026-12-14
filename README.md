# Zählerstand-Report per HTML-Mail für Home Assistant

Ein Automation-Blueprint für Home Assistant. Er verschickt regelmäßig einen Report zu den Zählerständen und Verbräuchen für **Wärme, Wasser, Strom und PV/Balkonkraftwerk** als HTML-Mail. Es werden keine Add-ons, keine HACS-Komponenten und keine externen Dienste gebraucht, nur die Bordmittel von Home Assistant und die SMTP-Integration.

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fit-infinity-de%2Fha-Energyreport%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fzaehlerstand_report.yaml)

<p align="center"><img src="docs/beispiel-mail.png" width="560" alt="Beispiel einer Report-Mail"></p>

## Inhalt des Reports

| Bereich | Inhalt |
|---|---|
| **Zählerstände** | Zählerstand am Stichtag, Verbrauch im Berichtszeitraum, Verbrauch seit 1. Januar und Prognose fürs ganze Jahr |
| **Kurzbewertung** | Hochgerechneter Jahresverbrauch mit Einordnung in eine Klasse (niedrig, mittel, erhöht, zu hoch) und Vergleich mit dem gleichen Zeitraum im Vorjahr |
| **Kosten & Abschläge** | Erwartete Jahreskosten nach deinem Tarif, gegengerechnet mit den Abschlägen. Ergebnis ist das voraussichtliche **Guthaben oder die Nachzahlung** pro Medium und insgesamt |
| **Solarstrom** | Bei PV-Zähler und Netzbezug: selbst genutzter und eingespeister Solarstrom, Eigenverbrauchsquote, Autarkiegrad und vermiedener Netzbezug in €. Mit Einspeise-Zähler gemessen, sonst über den Einspeiseanteil geschätzt |
| **Vergleich** | Balken mit den Verbrauchsklassen (Standardwerte aus Heizspiegel, Stromspiegel und BDEW, alle anpassbar) |
| **Monatsverlauf** | Ein Balkendiagramm pro Medium. Gemessene Monate sind kräftig eingefärbt, die Prognose hell |

- **Intervall:** monatlich, quartalsweise, halbjährlich oder jährlich.
- **1. Januar:** Es kommt immer ein **Jahresreport** mit den tatsächlichen Werten, ohne Prognose.
- **Optionale Zähler:** Jeder Zähler ist optional. Fehlt einer, bleibt er im Report einfach weg.
- **Darstellung:** Die Mail besteht nur aus Tabellen und Inline-CSS, ohne Bilder und ohne externe Inhalte. Sie wird deshalb auch in Outlook, Gmail und Apple Mail und auf dem Smartphone korrekt angezeigt.

---

## 1. Voraussetzungen

### 1.1 Home Assistant

- Eine aktuelle Home-Assistant-Version. Der Blueprint nutzt die Aktion **`recorder.get_statistics`** und ist mit **Home Assistant 2026.12** getestet.
  - Prüfen kannst du das unter **Werkzeuge → Aktionen** (bis 2026.7: *Entwicklerwerkzeuge*). Taucht die Aktion `recorder.get_statistics` in der Liste auf, passt die Version.
- Der **Recorder** muss laufen. Das ist der Standard. Die Zähler-Sensoren dürfen in der `recorder:`-Konfiguration **nicht ausgeschlossen** sein (`exclude`).

### 1.2 Anforderungen an die Zähler-Sensoren

Der Report rechnet mit den **Monatsend-Zählerständen aus der Langzeitstatistik**. Jeder Sensor muss deshalb Folgendes erfüllen:

| Anforderung | Wärme / Strom / PV | Wasser |
|---|---|---|
| Inhalt | **Absoluter Zählerstand** (Gesamtzähler, darf nicht täglich auf 0 springen) | **Absoluter Zählerstand** |
| `device_class` | `energy` | `water` |
| `unit_of_measurement` | **kWh** | **m³** |
| `state_class` | `total_increasing` oder `total` | `total_increasing` oder `total` |

> [!IMPORTANT]
> **Gebraucht wird der Zählerstand, nicht der Tagesverbrauch.** Der Report bildet die Differenz zwischen zwei Monatsend-Ständen. Sensoren, die täglich oder monatlich zurückgesetzt werden, liefern deshalb falsche oder negative Werte. Das betrifft z. B. einen *Verbrauchszähler*-Helfer (utility_meter) mit Zyklus oder einen Sensor „Verbrauch heute“. Nimm also den Sensor, der dasselbe anzeigt wie das Zählwerk am Gerät.

> [!NOTE]
> Die Einheit muss genau **kWh bzw. m³** sein. Ein Sensor in Wh oder Litern würde Werte um den Faktor 1.000 daneben liefern. Wie du einen passenden Sensor baust, steht in [Abschnitt 2](#2-fehlende-sensoren-anlegen).

### 1.3 Prüfen, ob Statistiken vorhanden sind

1. **Werkzeuge → Statistiken** öffnen (bis 2026.7: *Entwicklerwerkzeuge → Statistik*).
2. Den Sensor suchen. Er muss dort **ohne Fehlermeldung** auftauchen, und die angezeigte Einheit muss stimmen.
3. Steht dort ein Hinweis wie „Die Einheit hat sich geändert“ oder „Der Sensor hat keine Zustandsklasse mehr“, behebe ihn mit der angebotenen Schaltfläche, bevor du den Report einrichtest.

Alternativ siehst du es im **Energie-Dashboard** (**Einstellungen → Dashboards → Energie**). Was dort als Strom-, Wasser- oder Gasquelle auswählbar ist, hat in der Regel passende Statistiken.

### 1.4 Wie viel Historie nötig ist

- Langzeitstatistiken entstehen erst **ab dem Moment, in dem der Sensor existiert**. Rückwirkend werden keine Daten erzeugt.
- **Verbrauch und Kosten** brauchen den Zählerstand vom **Jahresende des Vorjahres**. Gibt es den nicht, nimmt der Report den ältesten vorhandenen Stand des Jahres als Startwert. Der Verbrauch davor fehlt dann.
- **Prognose:** Die noch fehlenden Monate des Jahres übernimmt der Report aus dem **gleichen Monat des Vorjahres**. Ohne Vorjahresdaten zählen diese Monate mit 0. Im **ersten Jahr fällt die Prognose deshalb zu niedrig aus**. Ab dem zweiten Jahr ist sie belastbar.

### 1.5 Mailversand (SMTP-Integration)

Der Report wird über die Home-Assistant-Integration **SMTP** verschickt.

1. **Einstellungen → Geräte & Dienste → Integration hinzufügen → „SMTP“**.
2. Felder ausfüllen:
   - **Server und Port** deines Mailservers, z. B. Port 587 mit **STARTTLS** oder 465 mit SSL/TLS
   - **Benutzername und Passwort**. Bei vielen Anbietern ist das ein App-Passwort.
   - **Absender**, z. B. `homeassistant@deine-domain.de`
   - **Empfänger**. Es können mehrere Adressen sein.
3. Danach gibt es eine Entität `notify.<name>`. Die wählst du später im Blueprint aus.

> [!TIP]
> Eine Testmail schickst du unter **Werkzeuge → Aktionen** mit `notify.send_message` an diese Entität. Kommt die Mail an, funktioniert auch der Report.

---

## 2. Fehlende Sensoren anlegen

Ein Blueprint kann keine Entitäten anlegen. Hat ein Zähler keinen passenden Sensor, legst du ihn **einmalig per Helfer in der Oberfläche** an. YAML ist dafür nicht nötig.

### 2.1 Es gibt nur einen Leistungssensor in W (z. B. Balkonkraftwerk, Wallbox, Shelly)

Ein **Integral-Helfer** macht aus der Leistung (W) einen Zählerstand (kWh):

1. **Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → „Integral-Sensor“** (Riemann-Summe).
2. Felder ausfüllen:
   - **Eingangssensor:** der Leistungssensor in W
   - **Integrationsmethode:** *Links*. Das passt bei Sensoren, die nur bei Änderungen melden.
   - **Metrisches Präfix:** *k (kilo)*
   - **Zeiteinheit:** *Stunden*
   - **Genauigkeit:** 3
3. Fertig. Der neue Sensor hat automatisch kWh, `device_class: energy` und `state_class: total`.

### 2.2 Der Sensor liefert die falsche Einheit (z. B. Wasser in Litern oder Strom in Wh)

Ein **Template-Sensor** rechnet die Einheit um:

1. **Helfer erstellen → „Template“ → „Template-Sensor“**.
2. Felder ausfüllen (Beispiel: Liter → m³):
   - **Zustandstemplate:**
     ```jinja
     {{ (states('sensor.wasserzaehler_liter') | float(0) / 1000) | round(3) }}
     ```
   - **Maßeinheit:** `m³`
   - **Geräteklasse:** *Wasser*
   - **Zustandsklasse:** *Gesamt, steigend* (`total_increasing`)
3. Für Wh → kWh genauso, mit `/ 1000`, Einheit `kWh` und Geräteklasse *Energie*.

> [!TIP]
> Damit beim Neustart keine Ausreißer entstehen, unter **Verfügbarkeitstemplate** `{{ has_value('sensor.wasserzaehler_liter') }}` eintragen.

### 2.3 Der Zähler ist gar nicht in Home Assistant

Dann brauchst du zuerst eine Ausleseschnittstelle. Übliche Lösungen:

| Zähler | Typische Anbindung |
|---|---|
| Stromzähler (moderne Messeinrichtung) | IR-Lesekopf an der optischen Schnittstelle, z. B. mit Tasmota/ESPHome und SML |
| Wärmemengen- und Wasserzähler mit Funk | wM-Bus-Empfänger, z. B. mit ESPHome oder wmbusmeters |
| Analoge Wasser- oder Gaszähler | Kamera mit „AI-on-the-Edge“ oder ein Reed-/Impulssensor |

Diese Lösungen liefern in der Regel direkt einen Gesamtzählerstand mit passender `state_class`.

---

## 3. Blueprint installieren

**Variante A: per Knopf (empfohlen)**

1. Oben auf **„Blueprint in Home Assistant importieren“** klicken.
2. Die eigene Home-Assistant-Instanz auswählen und **Blueprint importieren** bestätigen.

**Variante B: per URL**

1. **Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren**.
2. Diese URL einfügen:
   ```
   https://github.com/it-infinity-de/ha-Energyreport/blob/main/blueprints/automation/zaehlerstand_report.yaml
   ```

**Variante C: manuell**

Die Datei `blueprints/automation/zaehlerstand_report.yaml` nach `config/blueprints/automation/zaehlerstand_report/` kopieren. Danach unter **Werkzeuge → YAML** die Automationen neu laden.

**Updates:** **Blueprints → ⋮ → Blueprint erneut importieren**. Deine Einstellungen bleiben dabei erhalten.

---

## 4. Konfigurieren

**Blueprints → „Zählerstand-Report per HTML-Mail“ → Automation erstellen**

### Zähler

| Feld | Beschreibung |
|---|---|
| Wärme | Zählerstand Fernwärme bzw. Wärmemengenzähler in kWh (bei Gas: Energie in kWh) |
| Wasser | Zählerstand Wasser in m³ |
| Strom-Netzbezug | Zählerstand Bezug aus dem Netz in kWh |
| PV-/Balkonkraftwerk-Ertrag | Gesamtertrag in kWh. Wird nur angezeigt und für den Gesamtstromverbrauch genutzt, ohne Kosten |
| Strom-Einspeisung | Zählerstand der Einspeisung ins Netz in kWh, z. B. das Register 2.8.0 vom Lesekopf am Stromzähler. Ist er gesetzt, wird der Gesamtstromverbrauch **gemessen** (Netzbezug + PV-Ertrag − Einspeisung) statt über den Einspeiseanteil geschätzt. Das gilt nur, wenn seine Langzeitstatistik mindestens so weit zurückreicht wie die des PV-Zählers; sonst würde die Einspeisung vor Beginn der Aufzeichnung fehlen und der Eigenverbrauch auf 100 % springen. Bis dahin rechnet der Report mit dem geschätzten Einspeiseanteil und nennt den Grund in der Fußnote |

Alle Zähler sind optional. Nicht vorhandene Zähler einfach leer lassen.

### Bericht & Versand

| Feld | Standard | Beschreibung |
|---|---|---|
| SMTP-Benachrichtigung | – | Die `notify`-Entität aus [1.5](#15-mailversand-smtp-integration) |
| Berichtsintervall | quartalsweise | monatlich, quartalsweise, halbjährlich oder jährlich. Am 1. Januar kommt immer der Jahresreport |
| Versandzeit | 00:30 | Erst etwas nach Mitternacht, damit die Statistik der letzten Stunde des Vormonats schon fertig berechnet ist |
| Berichte erst ab | leer | Vor diesem Datum wird nichts verschickt. Praktisch, wenn ein Bericht noch anderweitig erstellt wird oder die Datenbasis erst später vollständig ist |
| Bezeichnung | Mein Zuhause | Erscheint in der Kopfzeile und im Betreff |
| Wohnfläche, Personen | 130 m², 2 | Grundlage für kWh/m² und l/Person·Tag |

### Tarif & Abschlag (Wärme, Strom, Wasser)

| Feld | Hinweis |
|---|---|
| Arbeitspreis | ct/kWh, **brutto** |
| Fixkosten bzw. Grundpreis pro Jahr | € pro Jahr. Bei Fernwärme: Grund-, Leistungs- und Verrechnungspreis zusammen, z. B. 10 kW × 30,00 € + 80,00 € = 380,00 € |
| Wasserpreis | €/m³. Wenn du getrennte Preise hast, Wasser und Abwasser zusammenrechnen und den Grundpreis anteilig aufschlagen |
| Abschlag, Anzahl | Monatlicher Abschlag und Zahl der Abschläge pro Jahr (bei vielen Versorgern 11) |
| Geschätzte Einspeisung | Anteil des PV-Ertrags, der ins Netz geht. Daraus wird der Gesamtverbrauch geschätzt: Netzbezug + PV-Eigenverbrauch. Wird genutzt, wenn kein Einspeise-Zähler gewählt ist oder dessen Statistik später beginnt als die des PV-Zählers |

### Vergleichsklassen (eingeklappt)

Obergrenzen für die Klassen *niedrig*, *mittel* und *erhöht*. Was darüber liegt, ist *zu hoch*. Dazu kommt jeweils ein Durchschnittswert.

| Medium | Standardwerte | Quelle |
|---|---|---|
| Wärme (kWh/m²·a) | 22 / 51 / 110, Ø 36 | Heizspiegel 2026 (Abrechnungsjahr 2025), Fernwärme, Gebäude ab Baujahr 2002 mit 80–150 m² Wohnfläche. Der Heizspiegel nennt keinen eigenen Durchschnitt, die Klasse „mittel“ gilt als Durchschnitt. Als Ø ist deshalb die Mitte dieser Klasse eingetragen |
| Strom (kWh/a) | 2.200 / 2.900 / 4.000, Ø 2.700 | Stromspiegel 2025, Haus, 2 Personen, ohne elektrische Warmwasserbereitung |
| Wasser (l/Person·Tag) | 92 / 137 / 185, Ø 122 | Eigene Einteilung um den BDEW-Bundesschnitt von 122 l |

> [!TIP]
> Bei anderer Personenzahl, anderem Energieträger (Gas, Öl, Wärmepumpe), anderem Gebäudealter oder einer Wohnfläche außerhalb von 80–150 m² die passenden Werte aus dem aktuellen [Heizspiegel](https://www.heizspiegel.de) bzw. [Stromspiegel](https://www.stromspiegel.de) eintragen. Beide erscheinen einmal im Jahr: der Heizspiegel im Herbst, der Stromspiegel im Frühjahr.
>
> Werte aus dem Heizspiegel 2026, Gebäude ab Baujahr 2002, 80–150 m², Obergrenzen niedrig / mittel / erhöht in kWh/m²·a: Erdgas 35 / 70 / 119, Heizöl 57 / 95 / 152, Fernwärme 22 / 51 / 110, Wärmepumpe 11 / 21 / 47, Holzpellets 43 / 85 / 144.

---

## 5. Testen

1. Die Automation öffnen und **⋮ → Aktionen ausführen** wählen.
2. Der Report wird sofort verschickt:
   - **Stichtag ist „jetzt“**, und der laufende Monat wird mit dem Vorjahresmonat bis zum Monatsende hochgerechnet.
   - Der **Betreff beginnt mit „TEST:“**.
3. Kommt keine Mail an, unter **⋮ → Traces** nachsehen. Dort steht, welcher Schritt fehlgeschlagen ist.

---

## 6. So wird gerechnet

| Größe | Berechnung |
|---|---|
| Zählerstand Stichtag | Stand der Langzeitstatistik am Ende des Vormonats (bei 00:30 Uhr also faktisch 00:00 Uhr) |
| Verbrauch pro Monat | Monatsend-Stand minus Monatsend-Stand des Vormonats |
| Verbrauch im Zeitraum | Stand Stichtag minus Stand am Ende des vorherigen Zeitraums |
| Prognose Gesamtjahr | Verbrauch seit 1.1. + Verbrauch der restlichen Monate aus dem Vorjahr |
| Kosten | Prognose × Arbeitspreis + Fixkosten bzw. Grundpreis pro Jahr |
| Ergebnis | Abschläge × Anzahl − Kosten (positiv = Guthaben) |
| Wärme je m² | Prognose ÷ Wohnfläche |
| Eigenverbrauchsquote | selbst genutzter PV-Strom ÷ PV-Ertrag |
| Autarkiegrad | selbst genutzter PV-Strom ÷ Stromverbrauch gesamt |
| Strom gesamt | Mit Einspeise-Zähler (Statistik ab Beginn des PV-Zählers): Netzbezug + PV-Ertrag − Einspeisung. Ohne: Netzbezug + PV-Ertrag × (1 − Einspeiseanteil) |

Am 1. Januar entfallen alle Prognosen. Der Report zeigt dann die tatsächlichen Werte des abgelaufenen Jahres.

---

## 7. Einschränkungen

- **Kalenderjahr:** Kosten und Abschläge werden immer fürs Kalenderjahr gerechnet. Ein Tarif- oder Anbieterwechsel im laufenden Jahr wird nicht anteilig berücksichtigt. Weicht dein Abrechnungszeitraum davon ab, ist das Ergebnis eine Näherung.
- **Keine Witterungsbereinigung:** Die Wärmewerte sind nicht witterungsbereinigt.
- **Nur SMTP:** Andere `notify`-Dienste (Mobile App, Telegram …) können kein HTML darstellen und werden nicht unterstützt.
- **Mailgröße:** Die HTML-Mail ist rund 30 KB groß.

---

## 8. Fehlersuche

| Problem | Ursache / Lösung |
|---|---|
| Sensor ist im Blueprint nicht auswählbar | Falsche oder fehlende `device_class`. Den Sensor nach [Abschnitt 2](#2-fehlende-sensoren-anlegen) umbauen oder in den Entitätseinstellungen „Anzeigen als“ setzen |
| Alle Werte 0 oder „–“ | Keine Langzeitstatistik, siehe [1.3](#13-prüfen-ob-statistiken-vorhanden-sind) |
| Negative oder riesige Monatswerte | Der Sensor wird zurückgesetzt oder hatte Ausreißer. Der Report liest den Zählerstand (`state`) der Statistik, nicht die Summe. „Statistik anpassen“ unter **Werkzeuge → Statistiken** hilft hier deshalb nicht. Lösung: einen echten Gesamtzähler verwenden, siehe [1.2](#12-anforderungen-an-die-zähler-sensoren) |
| Werte um Faktor 1.000 falsch | Einheit Wh bzw. Liter statt kWh bzw. m³, siehe [2.2](#22-der-sensor-liefert-die-falsche-einheit-z-b-wasser-in-litern-oder-strom-in-wh) |
| Keine Mail | Trace der Automation prüfen und SMTP-Integration testen, siehe [1.5](#15-mailversand-smtp-integration) |
| Fehler „Action recorder.get_statistics not found“ | Home Assistant ist zu alt und muss aktualisiert werden |

---

## 9. Einrichtung mit einem KI-Assistenten

Wenn du einen KI-Assistenten wie Claude oder Gemini mit Zugriff auf deine Home-Assistant-Instanz nutzt (z. B. über den MCP-Server **ha-mcp**), kann er die Einrichtung weitgehend übernehmen:

- Sensoren und Statistiken prüfen
- fehlende Helfer anlegen
- den Blueprint importieren
- die Automation konfigurieren und testen

Der Ablauf für den Assistenten steht in [AGENTS.md](AGENTS.md).

**Beispiel-Prompt:**

```text
Richte mir mit ha-mcp den Zählerstand-Report aus diesem Repo ein:
https://github.com/it-infinity-de/ha-Energyreport
Lies zuerst die AGENTS.md und halte dich an den Ablauf dort.
Frag mich nach Tarifen und Abschlägen und zeig mir jede Änderung, bevor du sie machst.
```

> [!IMPORTANT]
> Die SMTP-Integration richtest du **selbst** in der Oberfläche ein. Gib Passwörter und Zugangsdaten nicht in den Chat ein.

---

## Lizenz

[MIT](LICENSE) © 2026 Tobias Spangenberg, Infinity IT
