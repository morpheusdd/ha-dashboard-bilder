# HA Dashboard Bilder

Hintergrundbilder für die Home-Assistant-Dashboards. Die Bilder werden über jsDelivr eingebunden:

```
https://cdn.jsdelivr.net/gh/morpheusdd/ha-dashboard-bilder@main/<ordner>/<datei>.jpg
```

## energy-flow

Hintergründe für das Energy-Flow-Dashboard (Home Power Flow Card), 1536 × 768 (2:1).

| Szene | Tag | Nacht |
|---|---|---|
| Frühling | `fruehling-sonnig`, `fruehling-bewoelkt`, `fruehling-nebel` | `fruehling-nacht` |
| Sommer | `sommer-sonnig`, `sommer-bewoelkt`, `sommer-nebel` | `sommer-nacht` |
| Herbst | `herbst-sonnig`, `herbst-bewoelkt`, `herbst-nebel` | `herbst-nacht` |
| Winter | `winter-sonnig`, `winter-bewoelkt`, `winter-nebel` | `winter-nacht` |
| Schnee | `schnee-tag` | `schnee-nacht` |
| Weihnachten | `weihnachten-tag` | `weihnachten-nacht` |
| Ostern | `ostern-tag` | `ostern-nacht` |
| Halloween | `halloween-tag` | `halloween-nacht` |

Regen, Schnee, Hagel und Gewitter werden von der Karte als Animation über das Bild gelegt.

## geraete-icons

Geräte-Icons (PNG, transparent, längste Seite 256 px, auf den sichtbaren Bereich zugeschnitten) und sechs animierte WebP-Dateien für die Home-Assistant-Dashboards. Einbindung:

```
https://cdn.jsdelivr.net/gh/morpheusdd/ha-dashboard-bilder@main/geraete-icons/<ordner>/<datei>.png
```

| Ordner | Inhalt |
|---|---|
| `00_korrigierte_probe_icons` | Waschmaschine (Standbild, Animation, Ebenen), Hue Bridge, Sonos Playbar |
| `01_audio_smart_home` | Sonos, Echo Dot, Fire TV Stick |
| `02_netzwerk_tv` | FRITZ!Box, Zyxel-Switches, QNAP, Harmony Hub, Fernseher, Hue Lightstrip |
| `03_energie_roboter` | Anker, Hoymiles, Saugroboter, Mähroboter, UniFi-Access-Points |
| `04_sicherheit_steckdosen` | eufy, Meross, Shelly Plug |
| `05_smart_home_zubehoer` | Hue-Lampen, Zwischenstecker, Shelly Pro 3EM, Pumpe, Twinkly |
| `06_haushalt` | Haushaltsgeräte (Kessel, Wasserkocher, Kaffeemaschine, Trockner mit Animationen) |
| `07_mobilgeraete` | Handys und Tablets |
| `08_ergaenzungen`, `09_konsolen_und_cloud_key` | Weitere Geräte, Auto, Konsolen, Cloud Keys |

Die sechs animierten Geräte (Waschmaschine, Trockner, Wasserkocher, Kaffeemaschine, Heizkessel, Philips-TV) liegen unverändert in 512 × 512 px vor, damit Standbild, Animation und Ebenen deckungsgleich bleiben.
