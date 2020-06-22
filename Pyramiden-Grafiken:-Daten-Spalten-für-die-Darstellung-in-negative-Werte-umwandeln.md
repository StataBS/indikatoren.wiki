## Pyramiden-Grafiken: Daten-Spalten für die Darstellung in negative Werte umwandeln

### Erklärung:

Bei Grafiken mit template `populationPyramid001` müssen die Daten welche links von der 0-Linie erscheinen sollen negativ sein (im TSV und Tooltip aber positiv). 

![5157](https://user-images.githubusercontent.com/20966212/85276591-5dc28a00-b482-11ea-903e-9cd29036013b.png)


### Lösung:

Im Beispiel wird die erste Daten-Spalte im TSV mit `negateNumbersInColumn(1)` von positiven in negative Werte umgewandelt.

TSV: 

    "Alter"	"Weggezogene"	"Zugezogene"	"Saldo"
    "0-4"	3975	4113	138
    "5-9"	2422	2741	319
    "10-14"	1341	1989	648
    ...

JS:

    data: {
        parsed: function (columns) {
            //Negate the numbers in the column 1 to create the left side of the population pyramid
            var negateNumbersInColumn = function (columnIndex) {
                Highcharts.each(columns, function (column, i, c) {
                    if (i == columnIndex) {
                        Highcharts.each(column, function (item, j, v) {
                            if (typeof (item) == 'number') {
                                v[j] = -v[j];
                            }
                        });
                    }
                });
            };
            negateNumbersInColumn(1);
        }
    },


Für Saldo-Datenreihen muss der Tooltip-Wert dann wieder korrigiert werden, damit er für negative Werte auch negativ erscheint. Im Beispiel wird dies anhand des Series-Namen 'Saldo' gemacht:

    tooltip: {
        pointFormatter: function () {
            return '<span style="color:' + this.color + '">\u25CF</span> ' + this.series.name + ': <b>' 
                + Highcharts.numberFormat(this.series.name == 'Saldo' ? this.y : Math.abs(this.y), 0, ",", " ") 
                + '</b><br/>';
        }
    },


Bsp: 

https://statabs.github.io/indikatoren/chart-details.html?id=6019

https://statabs.github.io/indikatoren/chart-details.html?id=5157
