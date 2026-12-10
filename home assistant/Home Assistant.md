# Home Assistant

## OS

Im Raspberry Pi Imager:

Homeassistant wählen:

`Other specific-purpose OS` → `Home automation` → `Home Assistant`

![](img/2026-11-04-22-05-48-image.png)

## Einrichtung

Per Browser verbinden zu http://homeassistant.local

Benutzerkonto und Basisdaten eingeben.

## Argon ONE PI 4 V2

### FAN Speed

Um die Fan Speed einstellen zu können, müssen folgende Apps installiert werden:

Einstellungen -> Apps -> App installieren

Auf die 3 Punkte klicken -> Repositories -> Hinzufügen

Die URL https://github.com/adamoutler/HassOSConfigurator eintragen.

Einstellungen -> Apps -> App installieren -> *HassOS I2C Configurator* installieren.

Die App darf nicht im gesicherten Modus ausgeführt werden, da diese vollen Zugriff auf das System benötigt. Der gesicherte Modus muss also ausgeschaltet werden.

![](img/2026-11-08-22-48-41-image.png)

Wenn im Log steht: This Configurator did it's job, ist alles gut gelaufen. Nun muss noch 2x rebootet werden (Nach jedem Reboot muss die App gestartet werden).

Einstellungen -> Apps -> App installieren

Auf die 3 Punkte klicken -> Repositories -> Hinzufügen

Die URL https://github.com/adamoutler/HassOSArgonOneAddon eintragen.

Einstellungen -> Apps -> App installieren -> *Argon One Active Cooling* installieren. 

## EVCC

Einstellungen -> Apps -> App installieren

Auf die 3 Punkte klicken -> Repositories -> Hinzufügen

Die URL https://github.com/evcc-io/hassio-addon eintragen.

![](img/2026-10-03-18-27-31-image.png)

Einstellungen -> Apps -> App installieren -> *evcc* installieren.

## SSH installieren

Unter Einstellungen -> Apps -> App installieren -> Terminal& SSH 

Die Ausgewählte App installieren.

Folgende Schalter anschalten:

- Automatische Updates einschalten 

- Watchdog

- Automatische Updates

- In Seitenleiste anzeigen.

Damit ist der Dienst aber noch nicht per ssh erreichbar. Nur über die Browser Konsole kann das Terminal angesprochen werden.

## HTTPS

Schlüssel erzeugen:

    apk update
    apk add openssl
    openssl req -sha256 -newkey rsa:4096 -nodes -keyout /ssl/homeassistant.key -x509 -days 3650 -out /ssl/homeassistant.crt

Nun muss das Zertifikat in den Netzwerkeinstellungen eingetragen werden.

![](img/2026-11-15-07-39-28-image.png)

## EVCC konfigurieren

Im EVCC Assistenten untenstehende Einstellungen einstellen.

### SMA Wechselrichter hinzufügen

Es muss immer der SMA Hybrid wechselrichter in der Liste ausgewählt werden.

Protokoll Modbus TCP auswählen (Port 502 ID 3)

### Batterie hinzufügen

Gleiche Einstellungen wie beim Wechselrichter

### Zähler hinzufügen

![](img/2026-10-05-22-51-57-image.png)

![](img/2026-10-05-22-52-34-image.png)

![](img/2026-10-05-22-53-21-image.png)

![](img/2026-10-05-22-50-47-image.png)

### Heizung hinzufügen

Negative Leistung.

Unter /app_configs/49686a9f_evcc/evcc.yaml folgende Datei abspeichern:

```
# 1. Virtuelles Meter zur Leistungssimulation
meters:
  - name: wp_virtuelles_meter
    type: custom
    power:
      source: http
      uri: http://192.168.10.86/rpc/Switch.GetStatus?id=0
      jq: 'if .output == true then 2000 else 0 end'


# 2. Anbindung der Hardware (Shelly Pro 1)
chargers:
  - name: shelly_heizung
    type: template
    template: shelly
    host: 192.168.10.86       # IP-Adresse deines Shelly Pro 1 anpassen
    #standbypower: -2000       # Negativer Wert = Statischer Modus (2 kW Nennleistung)

# 3. Steuerungslogik & Schutz vor Takten
loadpoints:
  - title: Tecalor Wärmepumpe
    charger: shelly_heizung
    meter: wp_virtuelles_meter  # Verknüpft das virtuelle Messgerät mit diesem Ladepunkt
    mode: pv                  # Startet automatisch im PV-Überschussmodus
    enable:
      threshold: -2200        # Schaltet ein, sobald mindestens 1.700 W Überschuss vorhanden sind
      delay: 20m               # Der Überschuss muss mindestens 20 Minuten stabil anliegen
    disable:
      threshold: -100          # Löst den Ausschalt-Timer wenn weniger als  100 W eingespeist werden 
      delay: 30m              # Mindestnachlaufzeit / Verzögerung: 30 Minuten
```

## 

### EVCC Integration

- Im Marketplace

- nach *evcc - Solar Charging by marq24* suchen

- Die Integration herunterladen

- Unter Einstellungen -> Geräte & Dienste -> Integration hinzufügen -> evcc

- evcc konfigurieren

![](img/2026-10-27-22-13-06-image.png)

![](img/2026-10-27-22-13-31-image.png)

## Stiebel Eltron WP

Im Marketplace folgende Integration installieren:

![](img/2026-11-22-21-13-17-image.png)
