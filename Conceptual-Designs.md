## Conceptual Designs
Das _Conceptual Design_ stellt verschiedene Objekte, Attribute und Operationen, die dem Entwicklungsteam helfen, ihr Blühstreifenrechner-Prototyp (siehe Abschnitt Prototyp) umzusetzen. Aus den Ergebnissen der Konzeptmodellierung wurde anschließend das _Conceptual Design_ abgeleitet. Dazu gehört eine Beschreibung der Faktoren, wie z. B. Objekte, Attribute und Operationen, die in dem Nutzungskontext enthalten sind. Aus diesen Informationen wurde daraufhin ein Affinity Diagramm (siehe Abbildung AffinityDiagramm) und Navigationsmodell (siehe Abbildung Navigationsmodell) erstellt.

## Objekte/Attribute/Operationen-Tabelle

Die App ist eine nützliche Anwendung für alle, die daran interessiert sind, ihren Garten oder ihre Umgebung zu einer blühenden Oase zu machen. Die Objekt-, Attribut, Operationen-Tabelle kann in der Abbildung Objekte:Attribute:Operationen eingesehen werden. 

![Objekte:Attribute:Operationen](https://github.com/feyzakeles/Projekt-1/blob/main/images/Objekte:Attribute:Operationen.png)

## Affinity-Diagramm

Nach der Abbildungserstellung von Objekt-Attribut-Operationen (siehe Abbildung AffinityDiagramm) werden das Objekt und seine Operationen getrennt und wieder zusammengesetzt, um die Beziehung zwischen ihnen anzuzeigen. Weiterhin lässt sich aus den resultierenden Clustern   eine grobe Struktur des Systems ablesen.

![AffinityDiagramm](https://github.com/feyzakeles/Projekt-1/blob/main/images/Affinity%20Diagramm.png)


## Navigationsmodell

Für die zukünftige Implementierung des Blühstreifenrechners soll ein Navigationsmodell entwickelt werden, das den Benutzer durch die verschiedenen Funktionen und Schritte der Anwendung führt. In Abbildung Navigationsmodell wird ein Beispiel für ein solches Navigationsmodell präsentiert. Die Startseite der App kann eine Übersicht der wichtigsten Funktionen der App darstellen, wie beispielsweise die Möglichkeit, Blühstreifen auf einer Karte zu platzieren oder die Menge  an Saatgut für die angegebene Fläche zu berechnen. Über das Menü können Benutzer auf alle Funktionen der App zugreifen. Dies könnte eine Schaltfläche zum Platzieren von Blühstreifen oder eine Schaltfläche zum Anzeigen von Informationen über die App enthalten. Wenn ein Benutzer einen Blühstreifen hinzufügen möchte, wird er aufgefordert, den Standort auf einer Karte zu markieren und Informationen wie Größe, Art des Bodens und gewünschte Pflanzenarten einzugeben. In den Einstellungen können Benutzer ihre Präferenzen für die App festlegen, wie beispielsweise die Maßeinheit, in der die Größe von Blühstreifen angezeigt werden soll. Abschließend ist noch zum Erwähnen, dass die restlichen Cluster und Objekt können in [Miro-Board](https://miro.com/app/board/uXjVPPetzBg=/) aufgerufen werden.

![Navigationsmodell](https://github.com/feyzakeles/Projekt-1/blob/main/images/Navigationsmodell.png)

## Prototyp
Zum Abschluss des Projekts 1 wurde ein Prototyp erstellt, der auf einer Smartphone-
Ansicht basiert. Im ersten Prototyp, mit dem der Benutzer interagiert, sind Registrierungs-
und Login-Ansichten zu sehen (s. Anhang D, 18, 19, 20, 21 und 22). Der Benutzer muss
sich zuerst anmelden. Wenn der Nutzer bereits ein Konto besitzt, kann er sich direkt
einloggen. Wenn er kein Konto hat, sollte er sich zuerst registrieren.

<img width="432" alt="Bildschirmfoto 2023-04-01 um 20 22 00" src="https://user-images.githubusercontent.com/32927216/229308135-6adab0c7-10bc-4bfe-96fd-9832d613ec27.png">
<img width="422" alt="Bildschirmfoto 2023-04-01 um 20 22 09" src="https://user-images.githubusercontent.com/32927216/229308215-b07662fb-5be2-436e-95c0-a4a13a7678a5.png">
<img width="441" alt="Bildschirmfoto 2023-04-01 um 20 22 17" src="https://user-images.githubusercontent.com/32927216/229308244-85608e90-c3b6-45f4-b079-78689d939c51.png">



Im nächsten Prototyp öffnet der Benutzer das System und gelangt zur Startseite (Ka-
talog). Im Hauptbereich gibt es einen Slider, auf dem verschiedene Bienenweiden bzw.
Bienenpflanzen gezeigt werden. Das Ziel dabei ist es, Benutzer anzusprechen, die keine
bestimmte Pflanze suchen, sich aber für eine Pflanze interessieren. Unter dem Slider be-
finden sich zwei Buttons mit der Aufschrift Bienenpflanze und Bienenweide. In Abbildung
23 wurde „Bienenweide“ ausgewählt und in Abbildung 24 „Bienenpflanze“. Wenn ein Be-
nutzer auf einen der Buttons klickt, z.B. „Bienenweide“, öffnet sich eine Liste mit den
Bienenweide. Im Katalog können auch Pflanzen als Favoriten markiert werden, um später
darauf zurückgreifen zu können s. Abb. 25. Die favorisierten Pflanzen werden im Profil
des Benutzers gespeichert s. Abbildung 41. In der oberen rechten Ecke befindet sich eine
Filterfunktion, mit der die Suchergebnisse nach Marke, Einheit, Bereich und Aussaatzeit
gefiltert werden können s. Abbildung 26.


<img width="458" alt="Bildschirmfoto 2023-04-01 um 20 22 39" src="https://user-images.githubusercontent.com/32927216/229308282-fe2e3a78-05b3-47a9-8405-fb28d022b8d1.png">



Im oberen Bereich gibt es ein Suchfeld, in dem Pflanzen gesucht werden können s. Abbil-
dung 27. Nachdem der Nutzer eine Weide ausgewählt hat, gelangt er zur Ansicht, in der
alle Informationen zur jeweiligen Pflanze zu sehen sind. Zu den Informationen gehören
z.B. die pflanzliche oder tierische Erzeugnisart, die Verwendung im Innen- und Außen-
bereich, die Marke, besondere Merkmale, die Anzahl der Einheiten und die Aussaatzeit.
Nachdem der Benutzer sich für eine Weide entschieden hat, kann er über das „+“ in der
oberen Ecke die Erntezeit eintragen und somit seine eigene Erntezeitverfolgung starten (s.
Abbildungen 28, 29, 30. Alle Berechnungsergebnisse des Blühstreifenrechners und die Ern-
tezeitverfolgungen werden im Menüpunkt „Meine Pflanzen“ abgespeichert s. Abbildungen
31 und 32.
<img width="421" alt="Bildschirmfoto 2023-04-01 um 20 22 48" src="https://user-images.githubusercontent.com/32927216/229308287-9f91b4b7-fe4c-4589-ab76-fa2cd21f47b3.png">
<img width="448" alt="Bildschirmfoto 2023-04-01 um 20 22 56" src="https://user-images.githubusercontent.com/32927216/229308293-731da441-f775-4824-b52d-5ea75b2742bc.png">
<img width="448" alt="Bildschirmfoto 2023-04-01 um 20 23 05" src="https://user-images.githubusercontent.com/32927216/229308299-600e0298-f1b4-4024-a0a0-b59a16dcf7ef.png">


Abbildung 33 zeigt den Blühstreifenrechner, der in zwei Buttons für Fläche und Topf
unterteilt ist. Um die CO2-Emissionen zu berechnen, muss die angestrebte Fläche in
Quadratmetern eingegeben werden. Um herauszufinden, wie viele Monate Blütezeit noch
verbleiben, wird der geplante Erntemonat abgefragt, s. Abbildungen 34, 35 und 36. Das
Ergebnis der Beispielrechnung ist in Abbildung 37 zu finden. Um die CO2-Emissionen
eines Topfes zu berechnen, werden die Länge, Breite und Höhe des Topfes benötigt, s.
Abbildungen 38 und 39. Das Ergebnis ist in Abbildung 40 zu sehen.
Im Profil des Nutzers befinden sich allgemeine Profildaten sowie, wie erwähnt, die favori-
sierten Pflanzen, s. Abbildung 41.

<img width="462" alt="Bildschirmfoto 2023-04-01 um 20 23 14" src="https://user-images.githubusercontent.com/32927216/229308302-045bda0c-6916-4888-938c-9fc5c80edd57.png">
<img width="445" alt="Bildschirmfoto 2023-04-01 um 20 23 22" src="https://user-images.githubusercontent.com/32927216/229308307-d5c33dd0-13ac-416c-af56-479cc17eac28.png">
<img width="455" alt="Bildschirmfoto 2023-04-01 um 20 23 30" src="https://user-images.githubusercontent.com/32927216/229308312-497f61a9-23b2-49ef-8a83-72bc3704c688.png">
<img width="441" alt="Bildschirmfoto 2023-04-01 um 20 23 37" src="https://user-images.githubusercontent.com/32927216/229308318-a138eb9c-d554-4841-b980-474ed5b14e0a.png">
<img width="448" alt="Bildschirmfoto 2023-04-01 um 20 23 45" src="https://user-images.githubusercontent.com/32927216/229308322-8ebbddf2-ae7c-4e35-9ab9-eec9095a8706.png">



