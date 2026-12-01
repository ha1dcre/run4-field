# RUN4 FIELD für OP-1 Field

RUN4 FIELD v4 macht das OP-1 Field zum USB-MIDI-Controller für RUN4 auf dem iPhone oder iPad. Die App liefert Seiten, Parameterwerte und Transportstatus. Am Field steuerst du diese mit den vier Reglern, den Funktionstasten und dem Keyboard. Die Bilder stammen aus dem OP-1-Field-Emulator mit RUN4-Testdaten.

![RUN4 FIELD mit Tape-Wellenform, Loop, Pegeln und vier Parameterfeldern](images/tape.png)

## Installieren über Open Field

Du brauchst ein OP-1 Field mit OS **1.7.3**, installiertem **Open Field**, ein USB-Datenkabel und RUN4 mit Controller-Unterstützung auf iPhone oder iPad. RUN4 FIELD v4 wurde mit **Open Field 0.31 / Base 49** und dem Display-Profil **1.7** im Emulator geprüft. Falls Open Field fehlt, beginne mit dessen Installationsanleitung. [Open-Field-Anleitung](https://github.com/LaP0573/open-field/blob/main/docs/guide.md)

1. Lade [RUN4-FIELD-v4.zip](https://github.com/ha1dcre/run4-field/releases/latest/download/RUN4-FIELD-v4.zip) herunter und entpacke es. Für den Installer brauchst du die Datei `RUN4 FIELD.pack`.
2. Starte das OP-1 Field normal und verbinde es per USB-Datenkabel mit dem Computer.
3. Öffne den [Open-Field-Installer](https://lap0573.github.io/open-field/) in Chrome. Wähle **Connect** und füge über **+** `RUN4 FIELD.pack` hinzu.
4. Sende die Änderungen, bestätige mit **T1** am Field und warte den Neustart ab. Ein vorhandenes RUN4-FIELD-Pack wird beim Update ersetzt.

## Mit der App verbinden

1. Schließe das OP-1 Field per USB-Datenkabel an das iPhone oder iPad an und öffne RUN4. Das Field muss als USB-MIDI-Gerät verbunden sein.
2. Drücke am Field **Shift + Drop**. Während des Verbindungsaufbaus kann `PAIRING` erscheinen. Sobald die Verbindung steht, erscheint `USB` unten in der Transportzeile.
3. **Shift + Drop** bringt dich zurück zur normalen Field-Oberfläche. Mit **Metronom** kannst du die Verbindung zur App neu synchronisieren.

![RUN4 FIELD Help mit Öffnen, Verlassen, Reglern und USB-Neuverbindung](images/help-start.png)

## Von der Seite zum Parameter

Die Felder **K1–K4** entsprechen den vier Reglern von links nach rechts. Dreh den zugehörigen Regler, um einen Wert zu ändern. Mit **Shift** drehst du feiner.

| Am OP-1 Field | In RUN4 |
| --- | --- |
| **T1 / T2 / T3 / T4** | Home / ENV / LFO / FX |
| **Shift + T1 / T2 / T3 / T4** | Edit / GLO / ARP / SEQ |
| **Blau gedrückt drehen** | Fokus wechseln |
| **Ocker gedrückt drehen** | Spur wechseln |
| **Grau gedrückt drehen** | Unterseite wechseln |
| **T1 zweimal drücken** | Arbeitsbereiche öffnen |
| **T2–T4 zweimal drücken** | Parameterliste der gewählten Seitengruppe öffnen |
| **In einer Liste drehen** | Einträge durchgehen. **Blau klicken** wählt, **Drop** schließt |

Welche Parameter und Unterseiten erscheinen, hängt vom geöffneten RUN4-Arbeitsbereich ab.

![Auswahlliste für RUN4-Arbeitsbereiche](images/workspaces.png)

## Spielen, Transport und Aufnehmen

- **Keyboard** spielt die aktuelle RUN4-Spur. **Oktave − / +** schaltet die Oktave. Mit **Shift** wechselst du damit die Spur.
- **PLAY / STOP** steuern den Transport der aktuellen RUN4-Ansicht.
- **REC / Shift + REC** startet die Aufnahme bzw. Overdub in Ansichten, die das anbieten.
- **Lift** macht die letzte RUN4-Änderung rückgängig.
- **Tape** kann Wellenform, Loop, Playhead und fünf Pegel anzeigen. **Poly** und **TÓLF** zeigen den Piano Roll, sobald die App diese Ansicht öffnet.

![Piano Roll auf dem Field mit den Parametern der Poly-Seite](images/piano-roll.png)

## Hilfe und Fehlerbehebung

Drücke **Help**, um die Kurzanleitung auf dem Field zu öffnen oder zu schließen. **T1–T4** oder **Blau drehen** wechseln zwischen Start, Pages, Play und Browse.

| Anzeige oder Verhalten | Was du prüfen kannst |
| --- | --- |
| **CONNECT USB MIDI** oder **OFFLINE** | USB-Datenkabel, Anschluss am iPhone oder iPad und den USB-MIDI-Betrieb des Field prüfen |
| **WAITING FOR RUN4** oder **PAIRING** | RUN4 öffnen und **Metronom** am Field drücken |
| **WAITING FOR PAGE** | In RUN4 eine Seite öffnen oder am Field **T1** für Home drücken |
| **Shift + Drop** öffnet nichts | Nach dem Neustart im Installer prüfen, ob RUN4 FIELD unter den installierten Packs steht |
| **Pack entfernen** | Im Open-Field-Installer neben RUN4 FIELD **Remove** wählen und am Field bestätigen |

**Teststand.** V4 wurde im Emulator mit USB-MIDI-Eingaben, Transport, Tape- und Piano-Roll-Ansicht sowie allen Help-Seiten geprüft. Die USB-Verbindung wurde mit V2 am physischen OP-1 Field bestätigt.
