# Les amis, c'est la vie ! – Französisch Klasse 8

Interaktives Lern-Widget zum Thema **l'amitié et les sentiments** (Freundschaft und Gefühle).

## Inhalt

- **Spickzettel** (druckbar): Imparfait (Bildung, Stämme, Besonderheiten, Verwendung) und Adverbien (Bildung, Stellung im Satz)
- **Verbes irréguliers**: Übersicht (Présent, Participe passé, Imparfait-Stamm) mit Merkhilfen zu être, avoir, faire, vivre, croire, aller, boire, connaître, devoir, dire, écrire, lire, mettre, ouvrir, pouvoir, vouloir, prendre, savoir, venir, voir, dazu 5 Übungslevel (Bedeutung, Formen erkennen, Présent tippen, Lückensätze, Participe passé und Imparfait). Die Übersicht lässt sich verdecken (Selbsttest) und drucken.
- **Imparfait-Übungen**: 3 Level (Formen erkennen, Lücken füllen, Fehlerjagd)
- **Adverbien-Übungen**: 3 Level (Adverb bilden, Lücken im Satz, Wortstellung)
- **Vokabeln** aus „L'amitié et les sentiments – vocabulaire“: Karteikarten, Multiple Choice, Tippen (DE → FR und FR → DE), durchsuchbare und druckbare Vokabelliste
- **Boss-Level**: Imparfait und Adverbien in einer kleinen Geschichte
- **Gamification**: XP, Level, Sterne, Abzeichen, Combo-Bonus bei Antwortserien, Tagesziel (30 XP), Tage-Serie und Konfetti bei guten Ergebnissen. Der Fortschritt wird nur im Browser (localStorage) gespeichert, es werden keine Daten übertragen.

## Veröffentlichen mit GitHub Pages

1. Neues Repository auf GitHub anlegen und `index.html` sowie `README.md` hochladen.
2. Im Repository auf **Settings → Pages** gehen.
3. Unter **Build and deployment** als Source **Deploy from a branch** wählen, Branch `main` und Ordner `/ (root)`.
4. Nach kurzer Zeit ist das Widget unter `https://<benutzername>.github.io/<repository>/` erreichbar. Diesen Link kannst du an die Klasse weitergeben.

Das Widget besteht nur aus einer einzigen Datei (`index.html`) ohne externe Abhängigkeiten. Es funktioniert auch offline, wenn man die Datei lokal öffnet.

## Anpassen

- **Vokabeln**: Im Skriptteil von `index.html` gibt es das Array `VOCAB`. Die unregelmäßigen Verben stehen im Array `VERBS`. Jeder Eintrag hat `fr` (Anzeige), `de` (Anzeige), `accFr` und `accDe` (akzeptierte Antworten) sowie `emoji`. Bei Wörtern mit zwei Formen (z. B. *heureux/heureuse*) ist `pair:true` gesetzt. Beide Formen müssen dann geschrieben werden, die Reihenfolge und das Trennzeichen (`/`, `,`, `;`) sind egal.
- **Übungssätze**: Die Arrays `IMP1`, `IMP2`, `IMP3`, `ADV1`, `ADV2`, `ADV3` und die Funktion `bossQs` enthalten alle Aufgaben.
- **Farben**: Die CSS-Variablen am Anfang der Datei (`--or`, `--orange`, `--red`, `--cream`) in Rot und Orange.
