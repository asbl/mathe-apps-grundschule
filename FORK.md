# Klasse-5-Fork: Arbeitsregeln

Diese Datei gibt es nur im Fork. Sie steht absichtlich nicht in `README.md`, damit der
Rebase auf Upstream dort keine Konflikte erzeugt.

## Zweige und Remotes

- `main` ist ein reiner Nachbau von `upstream/main`. Hier wird nie selbst committet.
- `klasse-5` trägt alle eigenen Commits, oben auf `main`.
- `push.default=nothing`: Jeder Push nennt Remote und Zweig ausdrücklich, z. B.
  `git push origin klasse-5`. Ein versehentlicher Push nach `upstream` ist so ausgeschlossen.
- Commit-Sorten (Vorlage `.gitmessage`): `upstream:` = gedacht als PR für das Original,
  `lokal:` = bleibt im Fork.

## Was in dist/ versioniert wird

| Pfad | versioniert? | Grund |
| --- | --- | --- |
| `dist/*.html`, `dist/scorm/`, `dist/vorschau/`, `dist/texte/` | ja | klein, die Seite braucht sie |
| `dist/handbuch/bilder/`, `dist/handbuch/seiten.json` | ja | die Übersichtsseite zeigt Handbuchtexte mit diesen Bildern und Seitenzahlen; über die ganze Historie nur ca. 18 MB |
| `dist/handbuch/*.pdf`, `*.docx` | **nein** | jeder Neubau ca. 33 MB; machten über 870 MB der Historie aus |
| `dist/pakete/*.zip` | **nein** | entstehen bei jedem `build.py --index`/`--all` neu; über 420 MB der Historie |

Geregelt wird das mit `dist/handbuch/.gitignore` und `dist/pakete/.gitignore` (neue Dateien
statt Änderungen an der `.gitignore` von Upstream, deshalb ohne Konflikte beim Rebase).

Folgen:

- Lokal ist alles da: `python3 build.py --all --scorm` baut die Sammel-ZIPs,
  `python3 build.py --handbuch` baut PDF und DOCX.
- Eine aus diesem Repository veröffentlichte Seite (GitHub Pages) hätte keine Handbuch-Downloads
  und keine Sammel-ZIPs; die Knöpfe dafür liefen ins Leere. Diese Dateien gehören bei Bedarf
  als Anhang an ein GitHub-Release (siehe unten), nicht ins Repository.
- `dist/` nur committen, wenn sich die Auslieferung bewusst ändert, nicht nach jedem Probebau.

## Rebase auf Upstream (etwa halbjährlich)

```sh
git fetch upstream
git switch main && git merge --ff-only upstream/main
git switch klasse-5 && git rebase main
```

Erwartete Konflikte:

- **Handbuch-PDF/DOCX oder Sammel-ZIPs** („deleted by them“ / „modified by us“): Upstream hat
  die Dateien neu gebaut, der Fork hat sie aus der Versionierung genommen. Immer zugunsten
  des Forks lösen:

  ```sh
  git rm --cached -q --ignore-unmatch dist/handbuch/*.pdf dist/handbuch/*.docx dist/pakete/*.zip
  git rebase --continue
  ```

- **Übrige `dist/`-Dateien**: nicht von Hand zusammenführen (`.gitattributes` setzt `-merge`).
  Die Upstream-Fassung übernehmen (beim Rebase ist das `--ours`), den Rebase abschließen,
  dann neu bauen und das Ergebnis als eigenen Commit festhalten:

  ```sh
  git diff --name-only --diff-filter=U -- dist/ | xargs git checkout --ours --
  git diff --name-only --diff-filter=U -- dist/ | xargs git add --
  git rebase --continue
  python3 build.py --all --scorm && python3 build.py --handbuch
  ```

`rerere` ist eingeschaltet: Einmal gelöste Textkonflikte in Quelltexten werden beim nächsten
Mal wiederverwendet.

## Prüfen vor jedem Commit von dist/

```sh
python3 tests/check_dist.py
env -u LD_LIBRARY_PATH node tests/core.test.js
```

## Versionen

Ausgelieferte Stände bekommen ein annotiertes Tag `v<Upstream-VERSION>-fork.<n>`, z. B.
`v1.0-fork.1` (Upstream-`VERSION` steht in `build.py`). So lässt sich ein ZIP, das in einer
Lernplattform liegt, später einem Commit zuordnen. Handbuch-PDF und Sammel-ZIPs eines Stands
werden als Release-Anhang zum Tag hochgeladen:

```sh
git push origin v1.0-fork.1
gh release create v1.0-fork.1 dist/handbuch/*.pdf dist/handbuch/*.docx dist/pakete/*.zip
```

## Zweiter Rechner

```sh
git clone --filter=blob:none <fork-url> mathe-lernapps
```

Lädt alte Blobs erst bei Bedarf und spart den Großteil der Übertragung. Danach Identität,
`push.default=nothing` und `upstream` wie auf dem ersten Rechner einrichten.
