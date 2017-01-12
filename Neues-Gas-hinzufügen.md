Neue Gasarten müssen in der Datei `LCD.h` erfasst werden.

Dazu wird zuerst der master Branch des Repos ausgecheckt, und die Datei entsprechend geändert. Der geänderte master Branch wird dann commited und veröffentlicht.
```
git checkout master
# edit LCD.h
git commit -a -m "Gasart XYZ erfasst"
git push
```

Dann muss ein Branch für die neue Gasart erstellt werden. Dazu einfach den template Branch auschecken. Der git Parameter `-b` erstellt eine weiteren Branch, in diesem Falle mit dem Namen `XZY-0-100UEG-linear`, das muss natürlich entsprechend der Gasasrt angepasst werden.
```
git checkout -b XZY-0-100UEG-linear template
# Jetzt kann die Defines.h angepasst werden, anschliessend wird sie commited und publiziert
git commit -a -m "Defines für XYZ erstellt
git push
```

Jetzt kann das Projekt kompelliert, und eine HEX Datei erstellt werden.

[HEX Datei erstellen](generate HEX)