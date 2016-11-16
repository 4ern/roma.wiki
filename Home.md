#Vorwort
Ich nutze AutoIt schon lange nicht mehr zum purem Automatisieren von Anwendungen, sodern um komplexe eigenständige Anwendungen zu entwickeln.  Besonders stört mich dabei, dass die Logik in AutoIt sehr schwer von der Präsentation zu trennen ist und die Standard GUI-Elememte sehr unflexibel sind. Will man etwas Anspruchvolleres erstellen, muss man sich mit GDI rumschlagen und zig Zeilen Code für simple Effekte oder Animationen schreiben.

Mit diesen Gedanken im Kopf habe ich mich nach Alternativen umgeschaut und leider nichts gefunden, was mich meinen Vorstellungen entsprach. Deshalb habe ich mir eine eigene Lösung überlegt, um die Logik von der Präsentation zu trennen und zudem HTML & CSS in meiner GUI in vollem Umfang nutzen zu können. Daraus entstand die Idee zu diesem Framework.

###Ziel des Frameworks

- MVC Entwicklung mit AutoIt
- HTML & CSS GUI in AutoIt
- Besseres und moderneres Packagesystem(UDF) like [npm](https://www.npmjs.com/)
- CLI-Unterstützung like [Laravel Artisan](https://laravel.com/docs/5.0/artisan)
- schnellere und struktuiertere Entwicklung von Anwendungen

###Unterstützung
Ich habe leider nicht mehr viel Zeit für das Projekt, da ich zum zweiten Mal Nachwuchs bekommen habe und nun ein Job Wechsel bevorsteht, bei dem ich mich intensiv mit AngularJs auseinander setzen muss. 
Daher dachte ich mir, bevor das Projekt verstaubt und irgendwo in meinem Computer untergeht, teile ich es und bitte euch um Unterstützung, dieses Projekt weiterzuentwickeln.

> Das Framework dient in erster Linie zur Entwicklung von eigenständigen Applikationen.

###Inhalt des Frameworks

- Alle notwendigen Settings sind vorkonfiguriert, man kann sofort mit der Logik oder der View beginnen.
- Alle Settings sind an einem Ort.
- Die Logik(Controller) und die Presentation(View) sind klar voneinander getrennt.
- Entwicklung mit MVC-Struktur
- Man kann die GUI in realTimer entwickeln, ohne AutoIt ständig neu zu starten.
- GUI können in HTML & CSS entwickelt werden.
- Jede mögliche Grafik & Video Einbindung ist möglich (.png, .gif usw.). Alles, was in HTML5 & CSS3 möglich ist.
- JavaScript & Frameworks werden unterstützt.
- Debug Logs werden erstellt inklusive Konsolen Ausgabe.
- Das Framework ist Multinational. (Die Anwendung kann in mehreren Sprachen ausgegeben werden)
- Alle UDFs sind im Framework enthalten, Nachladen ist nicht nötig. 
- Auch die AutoIt UDFs sind im Framework enthalten. Somit wird sicher gestellt, dass bei verschiedenen AutoIt Versionen das Framework korrekt funktioniert.
- Das Framework bietet auch Funktionen, die für die Kommunikation zwischen AutoIt und HTML notwendig sind. Z. B. Auswertung von Formulardaten (GET & POST)(Dokumentation hierfür und Beispiele folgen noch.)
- Ich habe zudem eine Template Engine entwickelt. (Ähnlich wie Laravel Blade)
- Die Template Engine unterstützt If-Statements (Hätte gerne Hilfe, um auch Schleifen zu ermöglichen). Eine komplette Dokumentation der Template Engine und Beispiele werde ich noch veröffentlichen.
- Fast fertig ist ein Datenbank Package. Damit wird die Kommunikation mit Datenbanken ein absolutes Kinderspiel.

> *Bei diesem Framework habe ich mich stark von [**Laravel _PHP_ Framework** ](https://laravel.com/) inspirieren lassen, daher werden Laravel-Kenner viele Ähnlichkeiten bemerken.*

#Funktionsweise

![enter image description here](http://4ern.de/4ern/wp-content/uploads/2016/11/Zeichnung1.jpg)