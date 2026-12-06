# EOS Energiezentrale – Theme für Home Assistant

Ein Home-Assistant-Theme im Erscheinungsbild der Integration
[EOS Energiezentrale](https://github.com/szech77/HA_EOS_Akkodoktor_Energiezentrale):
türkiser Energiering, Solar-Gold und das dunkle Nachtblau des Panels. Hell- und
Dunkelmodus wechseln automatisch mit der Einstellung von Home Assistant bzw. des Browsers.

## Farben

| Rolle | Hell | Dunkel |
| --- | --- | --- |
| Primärfarbe (Buttons, Links, Schalter, Auswahl) | `#16737A` | `#55C7CB` |
| Akzent (aktive Zustände) | `#956400` | `#FFCB62` |
| Seitenhintergrund | `#EEF2F6` | `#10151D` |
| Karten | `#FFFFFF` | `#181F2A` |
| Text | `#162231` | `#EEF4FC` |
| Nebentext | `#4F6075` | `#A7B6CA` |
| Linien und Kartenrand | `#D4DEE9` | `#303C50` |

Türkis `#55C7CB`, Solar-Gold `#FFCB62`, Dunkel `#10151D` und Hell `#EEF4FC` sind die
Markenfarben der Integration. Auf hellem Grund erreicht das Original-Türkis nur einen
Kontrast von etwa 2:1; im Hellmodus verwendet das Theme deshalb das dunklere `#16737A`
desselben Farbtons (mindestens 4,9:1 auf allen hellen Flächen). Hintergründe, Karten,
Text, Statusfarben (Erfolg, Warnung, Fehler, Info) und die Farben des
Energie-Dashboards entsprechen denen des EOS-Panels.

Karten haben abgerundete Ecken (12 px), einen feinen Rand und keinen Schatten, wie die
Kacheln der Energiezentrale. Als Schrift dient die Systemschrift.

## Installation

### Über HACS

1. HACS → oben rechts **⋮** → **Benutzerdefinierte Repositories**.
2. Die Adresse dieses Repositorys eintragen, Typ **Theme**.
3. **EOS Energiezentrale Theme** herunterladen.
4. Weiter mit **Theme aktivieren**.

### Manuell

1. Die Datei `themes/eos_energiezentrale.yaml` in den Ordner `themes` der
   Home-Assistant-Konfiguration kopieren (z. B. `/config/themes/`).
2. In `configuration.yaml` die Themes einbinden, falls noch nicht vorhanden:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

3. Home Assistant neu starten oder die Aktion `frontend.reload_themes` ausführen.

### Theme aktivieren

Im eigenen **Profil** unter **Theme** „EOS Energiezentrale“ wählen und den Modus auf
**Automatisch** lassen (oder fest Hell bzw. Dunkel wählen). Für alle Benutzer als
Standard: Aktion `frontend.set_theme` mit `name: EOS Energiezentrale`.

## Hinweise

- Das Panel der Energiezentrale bringt seine Farben selbst mit und sieht mit und ohne
  dieses Theme gleich aus; das Theme gleicht die übrige Oberfläche daran an.
- Das Theme bezeichnet die Integration EOS Energiezentrale. Es ist kein offizielles
  Design von Home Assistant, Akkudoktor EOS oder einem Gerätehersteller.

## Lizenz

Apache License 2.0, siehe [LICENSE](LICENSE).
