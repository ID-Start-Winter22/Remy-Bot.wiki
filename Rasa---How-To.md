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

