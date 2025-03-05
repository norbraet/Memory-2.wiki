# Hardware
## Zentrale Steuereinheit
Der Raspberry Pi 5 bildet das Herzstück des Projekts. Er verbindet alle Eingabe- und Ausgabekomponenten und wird über eine 5V/5A-Stromversorgung betrieben, um ausreichend Leistung für alle Module bereitzustellen.

## Eingabegeräte
### Touchscreen-Modul
Dieses Modul ermöglicht direkte Berührung Interaktionen. Es wird über ein Micro-USB-Kabel angeschlossen, wobei das Touchpanel über dedizierte Treiber und Schnittstellen angesteuert wird.

### Ultraschallsensor (HC‑SR04)
Der HC‑SR04 misst Entfernungen, indem er Ultraschallimpulse aussendet und die Zeit bis zum Echo Signal erfasst. Typischerweise wird er mit 5V betrieben, wobei der Trigger von einem 5V-Ausgang des Pi angesteuert wird.

### Kameramodul 3
Dieses Modul ist über den CSI-Anschluss mit dem Pi verbunden und dient der Gesichtserkennung bzw. der Überwachung der Bildbetrachtung. Es ermöglicht hochauflösende Foto- und Videoaufnahmen, was die Erkennung von aktiven Blicken unterstützt.

## Ausgabegeräte
### Bildschirm
Über ein Micro-HDMI-Kabel wird ein externer Monitor angeschlossen, der die Bilder anzeigt. Das Display dient nicht nur der optischen Darstellung, sondern auch als visuelles Feedback-Element für den Nutzer.

### LED-Modul
Dieses Modul, angeschlossen an die GPIO-Pins, kann in verschiedenen Farben leuchten und visuelle Rückmeldungen oder Zustandsanzeigen (z. B. für Interaktion oder Warnsignale) bereitstellen.

### Vibrationsmodul
Ebenfalls über GPIO angesteuert, enthält dieses Modul einen vibrierenden Massekörper, der durch einen elektromagnetischen Schwingkreis und eine Feder bewegt wird. Es liefert haptisches Feedback, das den Interaktionsprozess zusätzlich unterstützt.

# Software
## Programmiersprachen und Framework
Das System wird in Python programmiert, da es eine breite Unterstützung für Hardware-Schnittstellen und Bildverarbeitung bietet.

## Verwendete Bibliotheken
### GPIOZERO
Vereinfachte Steuerung von GPIO-basierten Komponenten (LEDs, Vibrationsmotoren, Sensoren).

### evdev
Erfassung und Verarbeitung von Touch-Events über den Touchscreen.
### picamera 2
Direkter Zugriff auf das Raspberry Pi Kameramodul zur Bildaufnahme und Gesichtserkennung.
### OpenCV
Bildverarbeitungsbibliothek zur Gesichtserkennung und Analyse der Blickrichtung.
### Pygame
Darstellung von Bildern, Animationen und Benutzeroberflächen auf dem Bildschirm.
### Numpy
Unterstützung mathematischer Berechnungen, insbesondere für Vektoren, Matrizen und Bildoperationen.


## Softwarearchitektur
Das Ziel ist es eine Architektur zu erschaffen, indem Prozesse parallel ausgeführt werden können. Dies ist grundlegend, da jeder Sensor für sich die Daten auslesen muss, diese filtern muss und in einer strukturierten Form es an die Kern-Logik übergeben muss. Aus diesem Grund basiert das System auf einer “Event-Driven” Architektur (EDA) in Kombination mit einer service-orientierten Struktur (SOA). Sensoren und Ausgabekomponenten laufen als eigenständige Services in separaten Threads und kommunizieren untereinander über eine eigens entwickelte Message-Queue Architektur. Durch die Nutzung von Threads, musste eine thread-sichere Struktur genutzt werden zur Kommunikation zwischen den Threads. Durch diese Herangehensweise ist eine lose Kopplung zwischen den Komponenten möglich und schafft eine Grundlage zur Erweiterbarkeit.

### Threading
Jeder Service implementiert die Funktionsweise von seinem eigenen Thread selbst. Die Threading-Klasse (ThreadedService) bietet lediglich die Handhabung von den Threads an, wie das Starten, das Ausführen der Logik und das Stoppen. 

### Messaging
Über eine eigene Kommunikationsklasse (MessagingService) können Nachrichten empfangen und versendet werden. Dazu sind eingehende und ausgehende Kanäle, welche die Python eigenen Queues sind, angelegt. Für die Nachrichten wurde ebenfalls eine eigene Struktur überlegt, indem angegeben werden kann, an wen die Nachricht gesendet werden soll, was der Inhalt dieser Nachricht ist und optionale Metadaten. Für jeden Empfänger existiert auf der globalen Ebene ein Enum, das den Namen des Empfängers angibt. Über dieses Enum können die einzelnen Empfänger identifiziert werden und deren Namen zum Versenden der Nachrichten genutzt werden. Es gibt für das Empfangen und für das Senden der Nachricht eigens implementierte Funktionen. Für das Empfangen der Nachricht besteht die Möglichkeit mitzugeben, ob der Kanal auf eine Nachricht warten soll oder ob es nur den Kanal auslesen soll. Dies ist entscheidend, da manche Services auf eingehende Nachrichten warten, um ein dauerhaftes Abfragen des Kanals zu verhindern. Die Nachrichten werden nach dem First-In-First-Out (FIFO) Prinzip abgearbeitet.

Es gibt einen Hauptcontroller, welcher für die Verwaltung aller Sensoren und Output Instanzen zuständig ist. Dieser Controller initialisiert und startet für jede Instanz eine zusätzlichen Thread (QueueListenerThread), welcher den eingehenden Kanal des jeweiligen Services überwacht. Die Services selbst können ihren eigenen ausgehenden Kanal befüllen und überwachen selbst den eingehenden Kanal, um darauf zu reagieren. Um das System performant zu halten, ist die Abfrage, ob etwas im Kanal ist, eine blockende Abfrage und wartet auf eine Nachricht. 

Dieses Messaging-Pipeline-System ähnelt einer Postelle, wo der QueueListenerThread als Poststelle agiert und die Nachrichten von Absender an Empfänger weiterleitet. Dies wurde bewusst so implementiert, damit die Absender nicht die Empfänger vollständig kennen müssen, sondern nur deren Adresse (in unserem Fall den Namen in Form des Enums) wissen müssen.

### Hauptkomponenten & Klassenstruktur
Es gibt eine Basis Klasse für die Sensoren (BaseSensor) und eine Basis Klasse für die Ausgabekomponenten (BaseOutput). Beiden Klassen werden als die gemeinsame Schnittstelle in dem Hauptcontroller genutzt, um die Instanzen zu verwalten. Außerdem implementieren die Basis Klassen die Kommunikations Klasse (MessagingService) und die Threading Klasse (ThreadedService). Beide Basis Klassen verfügen über die Möglichkeit ein Konfigurations Objekt zu erstellen. 

Konfigurationen werden für sowohl Sensoren als auch Ausgabekomponenten genutzt, um das Verhalten des jeweiligen Services zu bestimmen. Darin können Attribute wie die Wertigkeit der Sensoren, die Effektdauer der Interaktion, die Spanne von minimal Wert und maximal Wert, aber auch Werte, die die Sensoren für den Setup brauchen wie bspw. der korrekte Port an dem der Sensor angeschlossen wurde. Neben diesen aufgezählten Attributen gibt es noch weitere, die für die Funktionsweise der Services notwendig sind.

Für die Konfiguration werden Python Dataclasses benutzt. Dataclass ermöglicht es Objekte zu erstellen, indem zusammengehörige Daten gefasst werden können und diese auch zur Laufzeit veränderbar sind. Dies ist grundlegend wichtig, da für die Weiterentwicklung des Systems die Werte variabel bleiben müssen.

### Sensoren
Jeder Sensor nutzt über die geerbte Basis Sensor Klasse (BaseSensor) den Threading Mechanismus, um sich selbst korrekt zu initialisieren und anschließend in der parallel laufenden Funktion die Daten auszulesen, zu filtern und eine Nachricht an den ausgehenden Kanal zu hängen.


#### Ultraschallsensor
Der Ultraschall-Sensor empfängt über den GPIO Port die ausgelesenen Daten und sendet diese als Nachricht an den ausgehenden Kanal. Um den Kanal nicht zu überfüllen mit doppelten Nachrichten, werden nur Nachrichten versendet, die kleiner oder größer als der zuletzt ausgelesene Wert ist. Dabei wird die Spanne in der Konfiguration von dem Sensor angegeben. Somit sendet der Ultraschall-Sensor nur Daten an den Empfänger, wenn die Änderung groß genug ist.

Die Nachricht selbst beinhaltet den Empfänger, welcher die Bild Ausgabe ist, die Wertigkeit der Interaktion und die Dauer des Effektes. Die Wertigkeit und die Dauer sind abhängig davon, wie die Konfiguration für den Sensor angegeben wird. Dies ist einer der Stellschrauben wie ein Charakter des BIlderrahmen beeinflusst werden kann.

#### Berührungs-Sensor
Der Berührungssensor empfängt die Events, die von dem Touch-Modul ausgespielt werden. Es wird lediglich auf das “TouchDown” Event reagiert und eine Nachricht versendet. Analog zu dem Ultraschall Sensor werden hier ähnliche Daten versendet, die in der Konfiguration des Berührungs-Sensors festgelegt sind. Zusätzlich werden die Metadaten an dieser Stelle genutzt, um der Bild Ausgabe einen fixen “Stage” mitzusenden. Dieser “Stage” Wert wird in der Konfiguration angegeben, ist ein Enum und wird in der Bild Ausgabe verwendet, um den aktuellen Zustand zu beschreiben. Wie der “Stage” Wert interpretiert wird, wird in der Bild Ausgabe genauer erklärt.

#### Kamera Sensor
Analog zu den Ultraschall Sensor und Berührungs-Sensor wird der Kamera Sensor ebenfalls über die Basis Sensor Klasse definiert und greift auf einen Skript für die Erkennung eines Gesichtes zu. Über die Konfiguration werden auch hier Wertigkeit, Effektdauer, ein “Stage” Wert und Parameter, welcher zur Gesichtserkennung genutzt werden. Darunter unter anderem ein Skalierungswert, um den das Bild von der Kamera für die Erkennung runterskaliert wird. Zusätzlich speichert sich der Kamera Sensor erkannte Gesichter ab und kann diese verfolgen. Damit wird ein erneutes Senden einer Nachricht verhindert und trägt zu einer besseren Leistung des Systems bei. Über die Konfiguration kann auch ein Schwellwert bestimmt werden, aber welcher Distanz ein Gesicht erkannt werden soll. Durch diesen Schwellwert kann der Charakter des Systems beeinflusst werden und kann von einer schnellen bis zu einer extrem langsamen Gesichtserkennung konfiguriert werden.


### Ausgabe Komponenten
Jeder der Ausgabe Komponenten (vorher im Text als Ausgabegeräte) erben von der Basis Ausgabe Klasse (BaseOutput) und nutzen parallel zu den Sensoren den Threading Mechanik (ThreadedService), die Nachrichten Kommunikations Kanäle (MessagingService) und ein Konfigurations Objekt. Die Funktionsweise unterscheidet sich zu der Basis Sensoren Klasse nicht. Es jedoch notwendig für die Verwaltung der Instanzen eine eigenständige Klasse zu haben.

#### LED Ausgabe
Die LED Ausgabe nutzt seinen Thread um auf einkommende Nachrichten aus dem eigenen Kanal (Queue) zu reagieren. Die LED Ausgabe wartet solange bis eine Nachricht ankommt. Sobald eine Nachricht empfangen wird, werden Distanz, Schwellwert und Effektdauer ausgelesen. Basierend auf den Schwellwert und auf die Distanz wird die Farbe der LED berechnet und angezeigt. Nach Ablauf der Zeit, welche die Effektdauer bestimmt, wird die LED von der LED Ausgabe ausgeschaltet und wartet erneut auf neue Nachrichten.

#### Vibrationsmotor Ausgabe
Die Vibrationsmotor-Ausgabe funktioniert analog zur LED Ausgabe, was die funktionsweise des eingehenden Kanals (Queue) ist. Die Nachricht wird jedoch eine andere sein und wird anders interpretiert. Bei den Vibrationsmotor werden lediglich Wertigkeit und Effektdauer mitgesendet. Die Wertigkeit ist eine Zahl zwischen 0 und 1 und bestimmt wie start der Motor vibrieren soll. Die Effektdauer bestimmt wie lange der Motor vibrieren soll. Nach Ablauf der Effektdauer schaltet der Vibrationsmotor sich selbstständig wieder aus und wartet auf weitere einkommende Nachrichten.

#### Bild Ausgabe
Die Bild Ausgabe (ImageDisplayOutput), im vorherigen Text als Bildschirm, benötigt zwei unterschiedliche Threads, um zu funktionieren. Eine weitere Besonderheit ist der interner Kanal (Queue) von der Bild Ausgabe (ImageDisplayOutput). Dieser wird verwendet um zwischen den zwei Threads, die zu der Bild Ausgabe gehören, kommunizieren zu können. Thread A wird verwendet, um eingehende Nachrichten von außen zu verarbeiten, eingehende Nachrichten von innen zu verarbeiten und anschließend das Bild anzuzeigen. Thread B wird verwendet, um den aktuellen Bild Zustand basierend auf den aktuellen Werten der Klasse zu berechnen. Beide Threads laufen parallel zueinander, greifen aber auf dieselbe Instanz zu und sind in der Lage dieselben Variablen zu verändern. Die eingehende Nachrichten in Thread A führen dazu, dass die Variablen passend zu der Nachricht angepasst werden und die Werte übernommen werden, so dass Thread B diese Werte dann auslesen kann und das Bild entsprechend bearbeiten kann. Nach dem Thread B die Bearbeitung abgeschlossen hat, wird das Bild über den internen Kanal (Queue) weitergereicht. Thread A kann dann diesen vor dem Anzeigen des Bildes auslesen und das aktuell berechnete Bild anzeigen.

In Thread B durchläuft das Bild verschiedene Stadien (Stage) in dem es sich befinden kann. Jedes Stadium (Stage) hat einen minimal Stufe und eine maximal Stufe. Sobald einer der Extrema erreicht werden, bestimmt das System das das nächste Stadium erreicht ist. Abhängig vom aktuellen Stadium werden unterschiedliche Filter für die Berechnung aufgerufen. Die Filter sind eigens implementiert und sind abhängig von der aktuellen Stufe des Stadiums und der Filterstärke. Ähnlich wie zu den anderen Services, kann auch die Bild Ausgabe (ImageDisplayOutput) über die Konfiguration sein Verhalten bestimmen wie bspw. die Filterstärke pro Stufe, die Grenzwerte für die Stadien, aber auch das Bild welches angezeigt wird.

Diese Trennung von diesen zwei Prozessen war notwendig, weil für die Anzeige des Bildes pygame genutzt wird, welcher die Restriktion hat, in dem Haupt-Thread laufen zu müssen, um auf die graphische Oberfläche (der Bildschirm) zugreifen zu können. 
