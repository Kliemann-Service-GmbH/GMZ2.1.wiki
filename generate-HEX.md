Der master Branch dieses Projekts enthält alle Dateien die nötig sind um eine funktionierende HEX Datei zu kompilieren. Ergänzt wird das Projekt durch Branches für die jeweiligen unterstützten Gas-arten. Diese sind in entsprechend benannten Branches zu finden.

```
# sicherstellen das vom master Branch aus operiert wird
git checkout master
# eine neuen, temporären, branch erstellen
git checkout -b merge
# die Defines aus dem Branch importieren von dessen eine Version erstellt werden soll
git checkout C5H12-0-100UEG-linear Defines.h
```

Nun kann kompiliert werden.

Zum Abschluss wird das HEX File in die Versionskontrolle aufgenommen.

```
git stash
git checkout C5H12-0-100UEG-linear
git stash pop
git add dist\default\production\GMZ2.1.production.hex
git commit dist\default\production\GMZ2.1.production.hex -m "HEX File hinzugefügt"
git push
# git clean -dfx
# git rm -r nbproject
```