![Rasa Logo](https://www.datocms-assets.com/30881/1636743855-rasaogimagegeneral.png?w=1000&fit=max&fm=jpg)

# Rasa Befehle:

1. rasa -h: Zeigt eine Übersicht der Funktionen von RASA.
2. rasa shell: Lässt dich mit deinem Chat Bot innerhalb des Terminals reden.
3. rasa shell --debug: Zeigt dir mehr Informationen an so das du besser nachvollziehen kannst was in deinem code möglicherweise nicht stimmt.
4.rasa train: Updated die letzten Veränderungen in deinem Chatbot so das du sie mit "rasa shell" testen kannst.

5. rasa run --cors "*:


Die Files: 

1. domain.yml:  Hier kommen alle deine files zusammen, also intents,actions, enteties, slots, responses etc.

2. config.yml: Hier können wir alles Konfigurationen für das machien learnig einstellen.

3. data ordner: Dieser Ordner enthält alle Daten von der dein Chatbot lernen kann.

4. nlu.yml: Hier sind Eispiele für deine intents(Absichten) und entities(Eigenschaften) drin.

5. stories.yml: Hier erstellst du Beispiele für eine mögliche conversation von der Rasa lernen kann.

6. rules.yml: Hier erstellst du regeln für deinen Dialog was der Chatbot darf und was nicht.



# Das Domain File:

Das ist wohl das wichtigste File in Rasa.

Was finde ich hier drin?

* Responses: Das sind die Antworten die dein ChatBot geben kann. System-driven

* Intetns: Das sind Kategorien der dinge die der Nutzer eingeben könnte. User Driven.

* Slots: Das sind Variablen (z.B: der Name des Users.) die während der Konversation von Chatbot genutzt werden um infos abzulegen und zu speichern. Sie könne vorübergehend gespeichert werden oder dauerhaft je nachdem wie man sie deklariert.

* Enteties: Das sind Informationen die aus einer Konversation extrahiert werden um sie später zu nutzen.

* Forms und Actions: Damit kann man festlegen nach welcher Logik der Chatbot vorgeht und welche dinge er tun kann (das kann sein das er sich zum Beispiel aus der Eingabe zweier Standorte erschließt das du eine Reise planst und er dir eine Route ausspuckt.)




**Responses (Chatbot -> User):**

Das sind die Antworten die man dem Chatbot zuweist. Diese Antworten gibt der Chatbot aus wenn er eine bestimmte Eingabe erhält die diese Antwort triggert.

Zum Beispiel: 

User: Ciao.
Chatbot: Goodbye.

Man kann die Antwort auch mit Variablen(Slots) füllen.


name = Remy
User: Ciao.
Chatbot: Ciao {name}! -> Ciao Remy!

Wenn der Slot keinen input bekommt Return er das word "None".

FIY: man kann hier auch statt text Bilder oder andere Formate ausgeben lassen.


**Intetnts (User -> Chatbot):**

Innerhalb des Domain Files kann man eine Liste anlegen bei die den Namen der Klassen versteht die wir nutzen um bei bestimmten eingaben des users einen bestimmten Intent zu erkennen.


Syntax der Response:

response:  --> Keyword

  utter_<name>: --> Immer mit utter beginnen danach mit Unterstrich den Namen der Response Class

  - text: "Das ist ein Beispiel" --> Text der ausgespuckt werden soll.


Info: Die intents bekommen ihre Informationen aus der nlu.yml



Enteties:


Slots:


Forms und Actions:



# Training Data und Rules


Es gibt verschiedene Daten Typen innerhalb von Rasa:

Pretrain Text Data:
- Language models
- Word embeddings
- etc.

User generated text:

- Zum Beispiel verschiedene arten von Begrüßungen.


Patterns of Conversation:

Also wie ein Gespräch ablaufen kann bzw. welche Reaktionen es auf bestimmte trigger gibt.


Am besten bekommt Daten wenn man echte Menschen mit der Maschine interagieren lassen kann und daraus die Daten zu ziehen.



**Was sind Stories?**

Das sind Trainingsdaten um deinen Chatbot eine Hilfestellung zu geben um in einer Konversation richtig reagieren zu können.

Das heißt wenn dein chatbot einen input bekommt den er nicht versteht schaut er durch all deine Stories und wertet aus ob er was finden kann was ähnlich ist und such daraus die beste Option aus wenn er aber nichts findet spuckt er aus das er es nicht verstanden hat was du wolltest.

Siehe hier für TED policy.


Wie bekomme ich solche Stories?

Entweder man hat eine Konversation mit dem Chatbot und füttert das machen learning damit oder man schreibt eigene Stories.


Man kann das Interactive learning benutzen dazu gibt es ein interface bei dem man beide Seiten haben kann man ist User und Bot gleichzeitig und versucht mit sich selbst eine Konversation zu führen.

Danach muss man den Assistent immer trainieren.


Aufbau einer Story
stories:
 - story: Name der Story
 steps: 
 - intent: Begrüßung --> User: Hallo
 - action: Antwort_begrüßung --> Chatbot: Hi wie gehts!
 - intent: Verabschiedung --> User: Ciao!
 - action: Antwort_Veraschiedung --> Chatbot: Danke, Bye!:)
 - Checkpoint: frage nach Feedback (optional) --> Chatbot: Waren meine Antworten hilfreich?

Checkpoints können dazu genutzt werden um neue Stories zu triggern.

Man sollte Stories aber kurz halten und nicht zu lang gestallten.

**Rules**

Sind kleine stücke eine Konversation die IMMER den selben Ausgang haben. Hier braucht man kein Machienlearning.

rules: 
  - rule: Begrüßungs Regel
  steps:
  - intent: Begrüßung
  - action: utter_begrüßung


Rules helfen deine Konversation zu strukturieren.

Eine gutes Anwendungsbeispiel wäre zum Beispiel dein Konto Guthaben zu checken.


**Intents**

Intetns sind Klassen bei der bei dem jeder Input einer Klasse zugewiesen wird. Das heißt wenn man kein Machienlearnig einsetzt muss man selbst alle Möglichkeiten einer Intent Klasse festlegen. 

Zum Beispiel:

nlu:
 - intent: greet_smalltak
   examples:
   - hi
   - servus
   - howdy
   - hey
   - sup
   - grias di!

Wenn du aber schon Daten gesammelt hast kannst du auch durch Daten Analyse diese art Content durch labeling sammeln.




# Custom Actions



**Dispatcher**(Versender) dieser Befehl erlaubt das senden von Nachrichten zurück an den User.

**Tracker** Der Tracker untersucht den vom User eingegebenen Text und sammelt wichtige informationen wie Intents Enteties und Slots.


**Domain** Damit kann der Bot auf die Daten im domain.yml file zugreifen.


Beispiel:

User: Hi, was kann ich mit **Tomaten** kochen?

Nun muss der Bot verstehen das **Tomaten** eine/die **Entitiey: Zutat** ist.

Dazu erstelle ich im nlu.yml folgendes:

- intent: search_recepie --> title des intent
  examples: | --> Beispiele für den bot zum nachschauen
  - Hey was kann ich kochen?
  - Hey was kann ich mit [Tomaten](zutaten) kochen? --> Beispiele für Optionen im Eingabe Text.
  - was kann man mit [Tomaten](zutaten) machen? --> (zutaten) verweist auf eine liste mit ähnlichen Optionen
  - kann man was mit [Tomaten](zutaten) kochen?
- lookup: zutaten --> Lookup Table für Optionen
  examples: |
  - tomaten
  - kartoffeln
  - zuccini
  - hackfleisch
  - karotten
  - fisch

Danach muss ich den intent in der rules.yml mit meiner action verbinden.

- rule: Tell me to cook
  steps: 
  - intent: search_recepie
  - action: action_search_recepie

In der domain.yml wird dann alles verknüpft

den intent in intents hinzufügen

intent:
 - search_recepie

in den entities den Look Up table hinzufügen:


entities:
 - zutaten

Und bei den actions die Action hinzufügen.

actions: 
  - action_search_recepie



Schließlich muss alles richtig konfiguriert werden.
Dazu gehen wir ins Config file:


Die Rule im rules.yml muss IMMER folgender maßen aussehen:

wir erstellen eine Class und geben ihr das Modul Action.

class NameDerAction(Action):
 

Innerhalb der Class erstellen wir zwei Methoden(das sind nur  Funktionen in einer Klasse).

es muss immer die def name() und die def run() geben 

name gibt den Namen der action zurück und run die eigentliche action also was es machen soll.

Attribute für run und name.... KOMMEN NOCH



## Socket IO




## Socket IO styling


**Beispiel für HTML**

 
<img width="686" alt="Bildschirm­foto 2022-11-24 um 14 41 24" src="https://user-images.githubusercontent.com/111286434/203798534-d6457d22-3300-4151-b1d4-62a169c01b3e.png">


<img width="706" alt="Bildschirm­foto 2022-11-24 um 14 40 13" src="https://user-images.githubusercontent.com/111286434/203798231-1223d39f-857d-4ab3-8f3f-9e3fc86c94c5.png">



