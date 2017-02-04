# Dokumentation Kälin & Joseph
### Klassen
**Main:**
Die Klasse 'Main' ist nur für das Aufrufen der Klasse 'Menu' zuständig.

**Menu:**
In der Klasse Menu kann der Benutzer auswählen nach was er suchen möchte.
Wenn der Benutzer 'Bücher' eingibt wird die Klasse 'Books' aufgerufen.
Wenn der Benutzer 'Filme' eingibt wird die Klasse 'Movies' aufgerufen.

**Books & Movies:**
Die beiden Klassen 'Books' und 'Movies' benutzen die Methoden der Klasse 'Multimedia', jedoch mit
anderen txt files.

**Multimedia:**
In der Methode 'startquestion' wird der User gefragt ob er eine spezifische Suche starten will. Antwortet der User mit 'no' wird er zurück zum Menü geleitet. Antwortet der User jedoch mit 'yes' wird er in die Methode 'specificSearch' weitergeleitet. In 'specificSearch' wird der User zuerst gefragt ob er nach einem Titel oder nach einem Autoren/Regisseur suchen möchte. Gibt de User 'Titel' ein, werden ihm alle Titel im txt file präsentiert. Gibt er 'Autor' oder 'Regisseur' ein, werden ihm alle Autoren oder Regisseure präsentiert.


**Filereader:**
In der Klasse 'Filereader' wird der Inhalt des, zuvor ausgewählten, txt files in einer 'List' zwischengespeichert.

**Reflexion:**
Das Projekt hat uns anfangs, bevor wir angefangen haben, ehrlich gesagt nicht wirklich gefallen. Jedoch haben wir uns, während wir mit dem Projekt angefangen haben, immer mehr für unser Thema interessiert und haben festgestellt dass das ganze nicht so einfach ist wie es aussah. In der ersten Version der Bibliothek haben wir die Vererbung nicht wirklich gut umgesetzt und hatten deshalb Redundanzen. Dies konnten wir später jedoch beheben. Gegen Ende sind wir ein wenig in Zeitdruck geraten, allerdings denken wir, dass wir das Projekt gut umsetzen konnten auch wenn nicht alles so lief wie geplant. Wir haben in diesem Modul vor allem gelernt wie man Vererbung richtig einsetzt und wie nützlich ein Klassendiagramm sein kann wenn man sich daran haltet.