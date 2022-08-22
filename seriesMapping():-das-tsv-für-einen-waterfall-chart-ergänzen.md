Beispiel: waterfall chart  
<img width="510" alt="image" src="https://user-images.githubusercontent.com/42339363/185892706-2c698c8b-6517-491f-b19d-eadb8e8dfe93.png">

Für gewisse Chart-Typen müssen den einzelnen Datenpunkten spezifische Optionen mitgegeben werden. Für den waterfall chart müssen die Daten aus dem tsv um die Optionen `isSum` und `color` ergänzt werden:
* Der Datenpunkt, welcher eine Summe und keine Abweichung darstellen soll, ist um `isSum:true` zu ergänzen. In diesem Fall ist das der Wert für 2021.
* Die Farben der Abweichungen werden mittels `series: [{ upColor: '#68AB2B', color: '#B00000'}]` definiert. Alle abweichenden Farben (in diesem Fall gelb für die erste und letzte Säule) müssen direkt beim jeweiligen Datenpunkt mittels `color` ergänzt werden.

Bei der Chart-Programmierung ohne externes tsv-File würde dies direkt im js-File gemacht werden:

```
        {
          "name": "2012",
          "y": 7210.5,
          "color": "#FABD24"
        },`

```
```
       {
          "name": "2021",
          "y": 5407.3,
          "isSum": true,
          "color": "#FABD24"
        }
```  
In der StatA-Highcharts-Umgebung ist das so nicht ohne weiteres möglich, da die im js-File definierten data-Optionen durch die Werte aus dem tsv überschrieben werden. Die Daten aus dem tsv können aber mittels `seriesMapping()` entsprechend ergänzt werden. Damit die Information für `isSum` und `color` nicht direkt ins tsv geschrieben werden muss, lässt sich das tsv direkt im js-File mittels `parsed` um zwei weitere Spalten ergänzen:

```
        data: {
            seriesMapping: [
                {
                    x: 0, y: 1, isSum: 2, color: 3
                }
            ],
            parsed: function (columns) {
                //define isSum by entry in first column
                var isSum = columns[0].map(function (val, i, arr) {
                    //column name
                    if (i == 0) {
                        val = 'isSum';
                    }
                    //column value
                    else {
                        switch (val) {
                            case columns[0].slice(-1)[0]: val = true; break;
                            default: val = null;
                        }
                    }
                    return val;
                });
                //define color by entry in first column
                var color = columns[0].map(function (val, i, arr) {
                    //column name
                    if (i == 0) {
                        val = 'color';
                    }
                    //column value
                    else {
                        switch (val) {
                            case columns[0].slice(-1)[0]: val = '#FABD24'; break;
                            case columns[0].slice(1)[0]: val = '#FABD24'; break;
                            default: val = null;
                        }
                    }
                    return val;
                });
                columns.push(isSum);
                columns.push(color);
            }
        },
```