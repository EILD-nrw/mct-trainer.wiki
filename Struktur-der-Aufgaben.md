Die einzelnen Aufgaben des Trainers wurden als `Question`-Interface definiert und in der `Questions.ts`-Datei in einer Liste abgespeichert.

## Aufbau des Aufgabenobjektes

### `id`

Die ID der Aufgaben ist eine einfache Integer-Zahl und wird für die Identifikation der Aufgaben verwendet. 

Beispiel:

```
id: 1930
```

### `category`

Die Kategorie-ID ist ebenfalls eine Integer-Zahl. Mit ihr werden die Aufgaben den jeweiligen Themenbereichen zugeordnet.

Die jeweiligen Kategorien lassen sich unter [/src/Helper/Categories.ts](https://github.com/EILD-nrw/mct-trainer/blob/master/src/Helper/Categories.ts) finden.

Beispiel:

```
category: 6
```

### `text`

Der Text ist die Aufgabenstellung die über der aktuellen Aufgabe angezeigt wird. 

Achtung: Je nach Aufgabentyp (multiple-choice / text) wird dieser Aufgabentext gegebenenfalls in den möglichen Lösungen fortgeführt oder ergänzt.

Beispiel:

```
text: 'Wenn zwei Relationen R und S in SQL mit einem Natural Join verbunden werden, dann'
```

### `explanation`

Die Erklärung wird auf der Evaluationsseite zu den jeweiligen Aufgaben angezeigt. In ihr sollten relevante Hinweise zur Lösung angegeben werden.

Beispiel:

```
explanation:
      'Ein Column-Constraint unterscheidet sich von einem Table-Constraint durch die Stellung im SQL-Befehl: \nDer Columns-Constraint wird durch ein Komma von der Spaltendefinition abgetrennt und kann sich nur auf einen Spalte beziehen.'
```

### `type`

Es gibt zwei Aufgabentypen die aktuell unterstützt werden: `multiple-choice` und `text`. Je nach Aufgabentyp ändern sich Anzeige der Aufgabe, sowie das Format der Antworten.

Beispiel:

```
type: 'multiple-choice'
```


### `answers`

Die Antworten zu einer Frage sind in einer Liste abgespeichert. Antworten sind dabei eigene Objekte die einen Text und eine Lösung haben. 

Die Lösung ist dabei abhängig vom Fragentyp entweder `true / false` (Multiple-Choice) oder der Lösungsbegriff (Text)

Beispiele:

Multiple-Choice
```
answers: [
      {
        text: 'stimmt',
        solution: 'true',
      },
      {
        text: 'stimmt nicht',
        solution: 'false',
      },
    ]
```

Text
```
answers: [
      {
        text: 'Die Anzahl der Nachfolger ist: ',
        solution: 'n+1',
      },
    ]
```