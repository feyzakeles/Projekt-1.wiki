Das Kapitel befasst sich mit der Struktur und Organisation des Programmcodes sowie der Systemarchitektur und der Funktionsweise des Systems im Allgemeinen. In diesem Kapitel werden die verschiedenen Komponenten der Anwendung sowie ihre Beziehungen und Interaktionen miteinander dargestellt.

Eine wichtige Komponente der Programmstruktur ist die Systemarchitektur, die beschreibt, wie die verschiedenen Module und Komponenten der Anwendung miteinander interagieren. In diesem Kapitel werden die wichtigsten Komponenten des Systems dargestellt, wie beispielsweise das Backend, die Datenbank und das Frontend.

Eine weitere Methode, um die Programmstruktur zu analysieren, ist die Hierarchical Task Analysis (HTA). Hierbei werden die einzelnen Aufgaben und Funktionen des Systems in einer hierarchischen Struktur dargestellt, um die Beziehungen zwischen den verschiedenen Funktionen und Prozessen des Systems zu verdeutlichen.

Ein Proof of Concept (POC) ist eine weitere wichtige Komponente, um die Programmstruktur zu analysieren. Hierbei wird ein Teil des Systems prototypisch implementiert, um die Machbarkeit und Funktionstüchtigkeit zu überprüfen und eventuelle Probleme und Herausforderungen frühzeitig zu identifizieren und zu lösen.

Abschließend werden in diesem Kapitel auch die Alleinstellungsmerkmale (Unique Selling Points, USP) der Anwendung herausgearbeitet. Hierbei werden die besonderen Funktionen und Eigenschaften der Anwendung hervorgehoben, die sie von anderen Anwendungen abheben und ihren Mehrwert für die Nutzerinnen und Nutzer verdeutlichen.

## Systemarchitektur
Die Systemarchitektur unterteilt das System in Teilsysteme und deren Komponenten. Sie beschreibt die Systemstruktur und die Schnittstellen. Die Systemarchitektur ermöglicht eine umfassende Sicht auf das System. Die untere Abbildung zeigt die Systemarchitektur von Healthybee.

![Systemarchitektur](https://github.com/feyzakeles/Projekt-1/blob/d4920a43eda4f54cc6eae6a4c481a76ad0fdfdc1/images/Systemarchitektur.png)

Die Architektur besteht aus drei Hauptkomponenten: dem Backend-Server, der MySQL-Datenbank und dem React Native Frontend. Die Backend- und Datenbankkomponenten können auf einem Server gehostet werden, während das Frontend auf mobilen Geräten ausgeführt wird.

Das Backend ist in Node.js geschrieben und bietet RESTful API-Endpunkte, die vom Frontend verwendet werden, um Daten zu speichern, abzurufen und zu aktualisieren. Das Backend kann auch eine Authentifizierungsschicht haben, die die Benutzeridentität verifiziert und autorisiert.

Die MySQL-Datenbank speichert die Daten der App und kann von den API-Endpunkten des Backends verwendet werden, um Daten abzurufen und zu speichern. Die Datenbank kann auch verschiedene Operationen wie Transaktionen, Indizes und Sicherungen unterstützen, um die Datenspeicherung effizienter und sicherer zu machen.

Das Frontend ist in React Native geschrieben und bietet eine native Benutzerschnittstelle für iOS- und Android-Geräte. Das Frontend verwendet die RESTful API-Endpunkte des Backends, um Daten abzurufen und zu aktualisieren, und bietet auch eine Benutzerschnittstelle zur Interaktion mit dem Benutzer. Das Frontend kann auch verschiedene native Funktionen wie GPS, Kamera und Benachrichtigungen nutzen, um eine bessere Benutzererfahrung zu bieten.

Zusammen bieten diese Komponenten eine robuste und skalierbare Architektur für eine mobile App, die auf verschiedenen Plattformen ausgeführt werden kann. Das System kann auch verschiedene Tools und Technologien verwenden, um die Entwicklung, den Test und die Bereitstellung zu erleichtern

## Proof of Concept
Der Proof of Concept (PoC) ist eine Methode, um die Machbarkeit und Funktionstüchtigkeit eines Konzepts oder einer Idee zu prüfen. Es ist ein vorläufiger Test, der dazu dient, das Potenzial eines Konzepts zu bewerten und seine Funktionsweise zu überprüfen, bevor es in die eigentliche Entwicklung geht. Der Proof of Concept soll zeigen, dass eine Idee umsetzbar ist, indem er demonstriert, dass das Konzept in der Praxis funktioniert. Die Abbildung proofofconcept gibt Informationen über die unterschiedlichen Funktionen, die Beschreibung, Exit-Kriterien und Fail-Kriterien sowie den Fallback.  Die Blühstreifenrechner-App soll Landwirten dabei helfen, Blühstreifen auf ihren Feldern anzulegen, um die Biodiversität zu fördern und damit die Artenvielfalt zu erhalten. Der Proof of Concept zeigt, dass die App tatsächlich in der Lage ist, die benötigten Daten zu sammeln, zu analysieren und dem Landwirt Empfehlungen für die Anlage von Blühstreifen zu geben. Für eine bessere Ansicht der Proof of Concept kann auf das  \href{https://miro.com/app/board/uXjVPPetzBg=/}{Miro-Board } zugegriffen werden.

![POC](https://github.com/feyzakeles/Projekt-1/blob/main/images/ProofOfConcept.png)

## Hierarchical Task Analysis HTA

Die _Hierarchical Task Analysis (HTA)_ ist eine Methode der Aufgabenanalyse, die es ermöglicht, komplexe Aufgaben in kleinere und überschaubare Teilprozesse zu unterteilen. Für das Umsetzen der Blühstreifenrechner-App kann HTAs helfen, die verschiedenen Schritte und Aufgaben zu identifizieren, die für die Entwicklung und den Betrieb der App erforderlich sind. Die unter stehenden Abbildung HTA stellt ein Beispiel für die Gesamtaufgabe eines Szenarios dar. Die HTA-Methode beginnt damit, die Gesamtaufgabe in Hauptaufgaben oder Zielsetzungen zu unterteilen. Für die Blühstreifenrechner-App könnte dies die folgenden Hauptaufgaben umfassen, und zwar: Applikation starten, Blühstreifen planen, Blühstreifen Informationen anzeigen und Pflanzen auswählen. Weitere Beispiele sind in Miroboard verfügbar. Insgesamt ist die Hierarchical Task Analysis HTA ein nützliches Werkzeug für die Aufgabenanalyse und Planung vor der Entwicklung. Durch die detaillierte Analyse der einzelnen Schritte und Aufgaben können die Projektbeteiligten sicherstellen, dass das Endprodukt genau den Anforderungen und Bedürfnissen der Nutzenden entspricht und effektiv und reibungslos funktioniert. Für weitere HTAs-Beispiele kann auf das  \href{https://miro.com/app/board/uXjVPPetzBg=/}{Miro-Board} zugegriffen werden.

![HTA](https://github.com/feyzakeles/Projekt-1/blob/main/images/HTA.png)

## Alleinstellungsmerkmale

Die Blühstreifenrechner-App bietet eine Vielzahl von Alleinstellungsmerkmalen (siehe Abbildung Alleistellungsmerkmale), die es zu einer unverzichtbaren Ressource für alle Stakeholder, unter anderem Hobbygärtner, Landwirte und Naturliebhaber machen. Im Folgenden sind einige der wichtigsten Funktionen der App aufgeführt:

![Alleinstellungsmerkmalle](https://github.com/feyzakeles/Projekt-1/blob/main/images/Alleistellungsmerkmale.png)

* **Personalisierte Empfehlungen:** Die App nutzt eine Vielzahl von Datenquellen, um den Benutzern personalisierte Empfehlungen für die Art von Blühstreifen oder Bienenweiden zu geben, die am besten zu ihren spezifischen Bedingungen und Bedürfnissen passen. Dabei werden Faktoren wie das Klima, die Bodenart und die verfügbaren Ressourcen (Geld) berücksichtigt, um ihnen die besten Optionen für ihre Region und Ihr Budget zu präsentieren.
* **Leicht verständliche Anleitungen:** Das Ziel ist es, Nutzenden nicht nur die besten Empfehlungen zu geben, sondern auch die dabei zu helfen, ihre eigenen Blühstreifen anzulegen. Deshalb werden leicht verständliche Anleitungen für den Anbau ihre eigenen Bienenweiden angeboten, einschließlich der Auswahl der richtigen Pflanzen, der Vorbereitung des Bodens und der Pflege der Bienenweiden. Darüber hinaus sollte sichergestellt werden, dass alle notwendigen Informationen zur Verfügung gestellt werden, um ihre eigenen erfolgreichen Blühstreifen anzulegen.
* **Bienenweiden nach Hektar berechnen lassen:** Mit der App können die Nutzenden ganz einfach die Fläche ihrer geplanten Blühstreifens oder ihrer Menge an Bienenweide berechnen lassen. Durch die Eingabe der Abmessungen ihrer Fläche berechnet die App automatisch die benötigte Menge an Saatgut und Pflanzen, um ihre Fläche erfolgreich zu begrünen.
Informationen über die Bedeutung von Blühstreifen: Die App bietet auch umfangreiche Informationen und Fakten über die Bedeutung von Blühstreifen für die Umwelt und die Artenvielfalt. Da es wichtig ist, das Bewusstsein für die Wichtigkeit von Blühstreifen zu schärfen und das Wissen mit anderen zu teilen. Hinzu werden auch paar Links zu weiteren Ressourcen zur Verfügung gestellt werden, damit Nutzende ihre Kenntnisse über das Thema vertiefen können.
* **Ausstattung einer Kalender-API:** zu guter Letzt wird die App mit einer Kalender-API ausgestattet, mit der Nutzenden benachrichtigt werden, wenn es Zeit ist, die Bienenweiden einzusäen. Es ist wichtig, die Blühstreifen in regelmäßigen Abständen zu pflegen, um ihre Schönheit und ihre positiven Auswirkungen auf die Umwelt zu erhalten. Mit der Kalenderfunktion kann terminiert werden, wann die Bienenweiden gesät oder gepflegt werden müssen.  