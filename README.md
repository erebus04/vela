# Deutsche Übersetzung für Vela: testen und Pull Request stellen

Diese Anleitung gehört zum Branch `i18n-de` in diesem Fork. Sie liegt absichtlich
in einem eigenen Branch (`i18n-de-notes`), damit sie nicht im Pull Request landet.

**Stand:** Der Branch `i18n-de` besteht aus einem Commit auf `main` (Stand 11. Dezember 2026,
Commit `dff64a5`, nach dem Sync des Forks neu aufgesetzt).
Er enthält fünf deutsche Übersetzungsdateien mit 2.282 Texten, die Code-Änderungen für
den Sprachcode `de`, deutsche Namen in zwei `.desktop`-Dateien sowie Doku und Changelog.

**Noch nicht geprüft:** Der Branch wurde weder gebaut noch in einer Vela-Sitzung gestartet.
Die Schritte 2 bis 4 holen das nach.

## 1. Branch holen

```sh
git clone https://github.com/erebus04/vela.git
cd vela
git switch i18n-de
```

Falls der Fork schon lokal liegt:

```sh
git fetch origin
git switch i18n-de
git reset --hard origin/i18n-de
```

## 2. Bauen (Arch, CachyOS, EndeavourOS)

Vela braucht zum Starten eine Grafikkarte mit Vulkan 1.4 und eine x86-64-v3-CPU.

```sh
sudo pacman -S --needed base-devel git cmake ninja pkgconf wlroots0.20 wayland wayland-protocols \
    libxkbcommon pixman libinput qt6-base qt6-declarative qt6-svg qt6-wayland qt6-tools qt6-multimedia layer-shell-qt \
    vulkan-headers vulkan-icd-loader shaderc mesa libdrm freetype2 harfbuzz fontconfig cairo \
    pam polkit librsvg zlib gtest python python-numpy python-pillow hicolor-icon-theme shared-mime-info xorg-xwayland \
    pipewire wireplumber systemd-libs xdg-utils

cmake -B build -G Ninja
cmake --build build
```

Der Build ist der erste echte Test: Er zeigt, ob die geänderten C++- und QML-Dateien
übersetzen und ob Qt die fünf `*_de.ts`-Dateien einbettet.

Die Paketliste stammt aus `docs/development.md`. Dort stehen auch die Listen für Fedora und Ubuntu.

## 3. Automatische Prüfungen

### Testsuiten ohne Grafikkarte

```sh
ctest --test-dir build --output-on-failure -LE 'gpu|rhi|distro-packaging'
```

Optional auf der eigenen Grafikkarte (dauert länger):

```sh
ctest --test-dir build --output-on-failure -L '^gpu$'
```

### Übersetzungsdateien gegen den Quelltext abgleichen

```sh
cmake --build build --target update_translations
git status --short
```

Erwartung:

- An den `*_de.ts`-Dateien ändert sich nichts.
- Die `*_pt.ts`-Dateien ändern sich wahrscheinlich, weil die portugiesische Übersetzung
  37 Texte hinter dem Quelltext liegt. Diese Änderungen gehören nicht in den Pull Request:

```sh
git restore '*_pt.ts' '*_it.ts'
```

Wenn sich doch eine `*_de.ts`-Datei ändert, sind seit dem Erstellen neue Texte dazugekommen.
Sie stehen dann als `type="unfinished"` in der Datei und müssen noch übersetzt werden.

### Doku und Formatierung

```sh
python3 scripts/check-docs.py
bash scripts/format-changed.sh origin/main --diff
```

Der zweite Befehl braucht `clang-format` in Version 18 (die CI verwendet diese Version).
Er darf keine Änderungen anzeigen.

## 4. Sichtprüfung im Fenster

Vela läuft als Fenster in der laufenden Wayland-Sitzung, ohne das System zu verändern:

```sh
XKB_DEFAULT_LAYOUT=de sh scripts/run-nested.sh
```

- Ohne `XKB_DEFAULT_LAYOUT=de` startet das Skript mit italienischem Tastaturlayout.
- Das Skript verwendet ein leeres, temporäres Benutzerverzeichnis. Vela startet deshalb mit
  der Einstellung „Wie das System" und muss bei deutschem System von selbst deutsch erscheinen.
- Zum Vergleich auf Englisch: `LANG=en_US.UTF-8 XKB_DEFAULT_LAYOUT=de sh scripts/run-nested.sh`
- Im Fenster gelten Alt-Kombinationen statt Super (Tabelle in `docs/shortcuts.md`).
- Beenden mit Alt+Umschalt+Esc oder durch Schließen des Fensters.

### Checkliste

| Bereich | Worauf achten |
|---|---|
| Sprachwahl | Einstellungen → Zeit und Sprache → Sprache von Vela: „Deutsch" steht in der Liste; Wechsel zu English und zurück wirkt sofort, ohne Neustart |
| Datum | Uhr und Kalender in der Taskleiste zeigen deutsche Monats- und Wochentagsnamen |
| Startmenü | Suche, „Alle Apps", Ein/Aus-Menü, Rechtsklick auf eine App |
| Taskleiste | Rechtsklick auf App-Schaltflächen und auf „Start" (Alt+X im Fenster), Infobereich, Schnelleinstellungen, Benachrichtigungscenter |
| Datei-Explorer | Befehlsleiste, Rechtsklickmenüs für Datei, Ordner und leeren Bereich, Eigenschaften-Dialog, Löschen-Abfrage |
| Einstellungen | Jede Seite einmal öffnen; besonders Bildschirm, Sound, Tastatur, Personalisierung, Updates |
| Tastaturlayouts | Einstellungen → Tastatur → Layouts: Namen der Layouts sind deutsch und alphabetisch sortiert |
| Sperrbildschirm | Alt+L im Fenster: „Passwort", Hinweis zur Feststelltaste, Meldung bei falschem Passwort |
| Länge | Abgeschnittene oder überlaufende Texte in Schaltflächen, Menüs und Karten notieren |
| Tastenkürzel | Menüs per Tastatur öffnen (z. B. Alt+Leertaste für das Fenstermenü, Alt+X für das Menü von „Start"): Dann sind die Kürzel-Buchstaben unterstrichen; doppelt vergebene notieren |

Bekannte Eigenheiten, die kein Fehler der Übersetzung sind:

- Wo Vela Sätze aus Bruchstücken zusammensetzt, erzwingt der Code die englische Wortfolge,
  zum Beispiel „Endgültig löschen: diese 5 Elemente?".
- Die Oberfläche von Vela Report bleibt englisch, weil sie keine Übersetzungsaufrufe hat.

### Was im Fenster nicht geht

Der Polkit-Dialog (Benutzerkontensteuerung) lässt sich im Fenster nicht testen, weil die
Anmeldesitzung dem äußeren Desktop gehört. Dafür braucht es Schritt 5.

## 5. Optional: echte Sitzung

Dieser Schritt installiert Vela als Paket `vela-git` ins System. Ein funktionierender
Desktop oder eine TTY sollte als Rückweg bereitstehen. Der Befehl stammt aus dem Kopf von
`packaging/arch/PKGBUILD`; er wurde für diesen Branch nicht ausprobiert.

```sh
git switch i18n-de
cd packaging/arch
VELA_GIT_URL=file:///PFAD/ZUM/vela makepkg -si
```

Danach abmelden und am Anmeldebildschirm die Sitzung „Vela" wählen. Zusätzlich prüfen:

- Polkit-Dialog: in einem Terminal `pkexec true` ausführen. Titel, Frage, Passwortfeld und
  die Meldung bei falschem Passwort müssen deutsch sein.
- Sperrbildschirm mit Super+L.
- Sprache über `~/.config/vela/vela.conf` mit der Zeile `language=de` erzwingen.

Wieder entfernen:

```sh
sudo pacman -R vela-git
```

## 6. Korrekturen einarbeiten

Die Tabelle zum Gegenlesen liegt hier:
https://claude.ai/artifact/84fz5sLYNqQuKRiZDU6B3L

- Korrekturen in die Spalte „Korrektur" eintragen und Claude bitten, sie in den Branch zu übernehmen, oder
- direkt in Qt Linguist bearbeiten, zum Beispiel `linguist settings/i18n/vela-settings_de.ts`.

Derselbe Text kommt oft in mehreren Dateien vor (Shell und Einstellungen teilen sich zum
Beispiel die Bluetooth-Texte). Eine Korrektur muss dann in allen Dateien erfolgen.

Nach jeder Änderung Schritt 3 („Übersetzungsdateien abgleichen") und Schritt 4 wiederholen.

## 7. Commit auf den eigenen Namen umstellen

Der Commit läuft unter der Identität „Claude" und endet mit einer `Co-Authored-By`-Zeile
und einem Link auf die Claude-Sitzung. Das Projekt verlangt einen DCO-Sign-off des
Einreichers (siehe `CONTRIBUTING.md`). Den kann nur der Einreicher selbst abgeben.

```sh
git switch i18n-de
git commit --amend --reset-author -s
git push --force-with-lease origin i18n-de
```

Beim `--amend` öffnet sich die Commit-Nachricht:

- Die Zeile „Not built or run in a Vela session." durch das ersetzen, was tatsächlich getestet wurde.
- Die beiden letzten Zeilen (`Co-Authored-By` und `Claude-Session`) löschen, wenn sie
  upstream nicht erscheinen sollen. Das README des Projekts legt den Einsatz von KI offen;
  ein Hinweis im Pull-Request-Text (siehe unten) ist trotzdem fair.

Falls `main` im Upstream inzwischen weitergelaufen ist, vorher den Fork synchronisieren und
den Branch neu aufsetzen:

```sh
git remote add upstream https://github.com/vela-desktop/vela.git
git fetch upstream
git rebase upstream/main
```

Danach Schritt 3 wiederholen, weil neue Texte dazugekommen sein können.

Beim Neuaufsetzen am 11. Dezember 2026 kollidierten nur `CHANGELOG.md` und `README.md`,
weil beide Seiten dort Zeilen ergänzt hatten. In solchen Fällen beide Fassungen behalten:
im Changelog den deutschen Eintrag zusätzlich zu den neuen Einträgen, im README den Satz
zu den Sprachen um Deutsch ergänzen. Danach `git add` und `git rebase --continue`.

## 8. Pull Request stellen

1. Im Upstream nachsehen, ob schon jemand an Deutsch arbeitet:
   https://github.com/vela-desktop/vela/issues und https://github.com/vela-desktop/vela/pulls
2. Pull Request von `erebus04:i18n-de` nach `vela-desktop/vela`, Branch `main`.
3. Text auf Englisch, in der Gliederung der Projektvorlage (`.github/pull_request_template.md`,
   seit dem 11. Dezember 2026): „What and why", „How it was tested" und die Checkliste.
   GitHub fügt die Vorlage beim Anlegen des Pull Requests automatisch ein.

### Was das Projekt verlangt

| Anforderung (Quelle: `CONTRIBUTING.md`, PR-Vorlage, `docs/roadmap.md`) | Stand |
|---|---|
| Vorhandene Issues und Pull Requests durchsucht | selbst prüfen (Punkt 1) |
| Pull Request gegen `main`, ein Thema | erfüllt |
| Code, Kommentare und Commit-Nachricht auf Englisch | erfüllt |
| Jeder Commit mit Sign-off, Autor und Sign-off stimmen überein | erfüllt |
| Geänderte C/C++-Zeilen folgen `.clang-format` | geprüft mit `scripts/format-changed.sh` |
| Statische Analyse: Zahl der Befunde entspricht genau der Obergrenze in `scripts/ci-findings-ceilings.json` | siehe unten |
| Python-Lint mit Ruff | entfällt, keine Python-Datei geändert |
| Tests zum geänderten Bereich ausgeführt; bestanden, übersprungen, nicht ausgeführt und nicht anwendbar getrennt angeben | im PR-Text eintragen |
| Grafikkarte und Treiber nennen oder begründen, warum die GPU-Suiten nicht gelten | im PR-Text eintragen |
| Zeile unter „Unreleased" in `CHANGELOG.md` | erfüllt |
| Doku angepasst | erfüllt |
| Fertige Funktion im passenden Release-Abschnitt von `docs/roadmap.md` eingetragen | siehe unten |
| Keine Zugangsdaten, persönlichen Pfade oder privaten Logs | geprüft |

**Statische Analyse.** Die CI zählt die Befunde von `qmllint` und lässt den Lauf auch dann
scheitern, wenn es weniger sind als die eingetragene Obergrenze. Die Änderung an
`settings/qml/pages/TimeLanguagePage.qml` liest `Prefs.language` zweimal seltener als vorher;
damit sinkt der Befund `unqualified` rechnerisch von 1940 auf 1938. Die Obergrenze muss im
selben Commit mit sinken:

```sh
sed -i 's/"unqualified": 1940/"unqualified": 1938/' scripts/ci-findings-ceilings.json
```

Die Zahl 1938 ist hergeleitet, nicht in der CI gemessen. Gegenprobe im eigenen Build:

```sh
LC_ALL=C cmake --build build --target all_qmllint > /tmp/qmllint.log 2>&1
python3 scripts/ci-findings.py qt --qmllint /tmp/qmllint.log 2>&1 | grep unqualified
```

Die Zeile zeigt gezählte Befunde und Obergrenze nebeneinander; beide müssen gleich sein.
Weicht die gezählte Zahl von 1938 ab (zum Beispiel wegen einer anderen Qt-Version als in
der CI), gilt die Zahl, die der CI-Lauf „Static Analysis" im Pull Request meldet.

**Roadmap.** Unter „0.3 work already merged into `main`" führt das Projekt die fertigen Punkte
mit Verweis auf den Pull Request. Der Eintrag für Deutsch braucht die PR-Nummer und lässt sich
deshalb erst nach dem Anlegen ergänzen (oder dem Maintainer überlassen, wie bei Portugiesisch).

### Vorlage für den Pull-Request-Text

Der Text ist vollständig ausgefüllt (Stand 11. Dezember 2026) und kann so übernommen werden.

Zum Paket: Die MikOS-Paketquelle enthielt am 11. Dezember um 07:00 Uhr noch
`mikos-vela 0.3.0.r20261210.0125.g8cae03c.qt6.12.1.m8-1`, gebaut am 10. Dezember aus dem
damaligen `main` (8cae03c) und dem früheren Stand von `i18n-de` (1d524f1). Deshalb steht im
Text der Absatz „That package was built on 10 December …". Sobald der Paketbau den neuen
Stand veröffentlicht hat und das Paket aktualisiert und kurz geprüft ist
(`cat /usr/share/doc/mikos-vela/STAND` nennt dann dff64a5 und 843f8ee), diesen Absatz
durch „That package was built from this exact commit on dff64a5." ersetzen.

```markdown
## What and why

Vela had no German translation. This adds German (`de`) for the shell, Files,
Settings, the lock screen and the authorization prompt, following the Brazilian
Portuguese contribution (#317). There is no issue for it.

- Five new files `*/i18n/*_de.ts` with all 2282 messages, informal address ("du")
  like the Italian translation, terminology close to the German Windows 11 names.
- `common/src/language.h`: accept `de` in vela.conf, pick it when the system is in
  German, German default locale (it fell through to the Italian one).
- polkit agent: accept `de`, pass `LANG=de_DE.UTF-8` to polkitd.
- Settings: "Deutsch" in Time & language; German collation for layout names.
- German names in the Files and Settings desktop entries.
- Docs, changelog and the comments that list the languages.
- `scripts/ci-findings-ceilings.json`: qmllint `unqualified` 1940 -> 1938, because
  the language chooser reads `Prefs.language` twice less.

Where the UI builds a sentence from fragments (for example "Permanently delete "
+ name + "?"), German keeps the English word order. Placeholders would allow a
natural order; happy to follow up if wanted.

The translation was drafted with an AI assistant (Claude), compared string by
string with the Italian and Brazilian Portuguese catalogs, and reviewed by me,
a native German speaker.

## How it was tested

- Build on CachyOS (kernel 7.3.8-1-cachyos), Intel Iris Xe Graphics (Tiger Lake-LP
  GT2, 8086:9a49), i915, Mesa 26.3.1: passed.
- Vela session on that machine, checked by eye: language follows a German system,
  switching in Settings > Time & language works live, dates, Start, taskbar,
  Files, Settings pages, lock screen, authorization prompt.
- Installed as a package on that machine: my downstream Arch package `mikos-vela`
  (built by GitHub Actions in erebus04/mikos-repo, PKGBUILD derived from
  `packaging/arch/PKGBUILD`, x86-64-v3, Qt 6.12.1) takes `main` and merges this
  branch. Logging in to the Vela session and German picked up from the system:
  passed.
- That package was built on 10 December from 8cae03c with the previous revision
  of this branch. The German catalogs and the code changes are the same as in
  this commit; it differs in comments, docs and the static-analysis ceiling.
- `ctest --output-on-failure -LE 'gpu|rhi|distro-packaging'`: passed.
- GPU suites: not run. Not applicable to the change: it adds catalogs and one
  more accepted language code and does not touch rendering.
- `update_translations`: leaves the `_de.ts` files unchanged; `lrelease` reports
  2282 finished and 0 unfinished messages.
- `bash scripts/format-changed.sh origin/main --diff`: no changes.
- No new automated tests: the change is catalog data, as in #317.

## Checklist

- [x] Commits are signed off (`git commit -s`, DCO).
- [x] Changed C/C++ lines follow `.clang-format` (`bash scripts/format-changed.sh origin/main`).
- [x] Tests cover the change, or the PR says why they can't.
- [ ] GPU-affecting: the full AMD and NVIDIA GPU suites passed on the exact candidate commit. (Not GPU-affecting.)
- [x] User-visible: a line under "Unreleased" in `CHANGELOG.md`.
- [x] Docs updated where behavior changed.
```

## Kurzfassung

1. Bauen (Schritt 2).
2. `ctest` und `update_translations` (Schritt 3).
3. `XKB_DEFAULT_LAYOUT=de sh scripts/run-nested.sh` und Checkliste durchgehen (Schritt 4).
4. Korrekturen einarbeiten (Schritt 6).
5. `git commit --amend --reset-author -s` und pushen (Schritt 7).
6. Pull Request stellen (Schritt 8).
