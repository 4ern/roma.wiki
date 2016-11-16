```html
├── config
    ├── aliases.au3
    ├── app.ini
    ├── gui.ini
    ├── onStart.au3
    ├── packages.au3
├── controller
├── model
├── storage
    ├── logs
├── vendore
    ├── AutoIt
        ├── Array.au3
        ├── Date.au3
        ├── GUIConstantsEx.au3
        ├── IE.au3
        ├── WindowsConstants.au3
    ├── roma
        ├── core
            ├── app.au3
            ├── container.au3
            ├── gui.au3
            ├── http.au3
            ├── loop.au3
            ├── request.au3
            ├── route.au3
            ├── template.au3
            ├── view.au3
                ├── errors
                    ├── 404.html
                ├── lang
                    ├── de_DE.ini
        ├── lang
            ├── default.ini
            ├── language.au3
        ├── error.au3
        ├── log.au3
        ├── mvc_inc.au3
    ├── trancexx
        ├── winHttpTimeFromSystemTime.au3
    ├── Ward
        ├── BinaryCall.au3
        ├── Json.au3
    ├── initial.au3
├── view
├── application.au3
├── LICENSE.md
├── README.md
```

 **config**
Hier befinden sich (wie der Name schon sagt) die Dateien zur Anwendungs- konfiguration.

> **aliases.au3** 
Hier werden (z.B wichtige) Funktionen in Funktionsvariablen deklariert.
**app.ini** 
Allgemeine Applikationseinstellungen und Opt-Settings
**gui.ini** 
GUI-Einstellungen
**onStart.au3**
Funktionen, die vor dem eigentlichen Anwendungsstart ausgeführt werden sollen
**packages.au3**
Include der Packages, die sich im Vendore-Ordner befinden

**controller**
Hier befinden sich die User-Controller. *__Es können auch Sub-Ordner erstellt werden.__*
**Achtung** Noch müssen die Controller Dateien in (*roma\vendore\roma\mvc_inc.au3*) inkludiert werden.

**model**
Hier befinden sich die User Models. *__Es können auch Sub-Ordner erstellt werden.__*
**Achtung** Noch müssen die Models-Dateien in (*\vendore\roma\mvc_inc.au3*) inkludiert werden.

**storage**
Im Urzustand des Frameworks, werden hier die Applikation-Logs abgelegt.
Dient auch zur Ablage von SQLite, JSON, XML Dateien etc. 

**vendore**
In diesem Ordner befindet sich die gesamte Framework Logik und die Packages(udf).
*In diesem Order musst du nichts machen, es sei denn du möchtest das Framework modifizieren.*

**views**
Hier befindet sich deine komplette View(Präsentation) (html, css, js usw.).

**application.au3**
Das Navigationssystem und zugleich das Kernstück der gesamten Applikation.
Hier kannst du die Wrapper Direktiven festlegen und die Root Logik anlegen.

>**Alle Dateien sind so gut wie möglich dokumentiert, so dass ich mir sicher bin, das du dich gut zurecht findest.**
