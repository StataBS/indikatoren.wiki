## Allgemeine Tipps und Tricks

### Visual Studio: Code einrücken mit Ctrl + Shift + F
In *Visual Studio Code* kann Programmiercode automatisch schön eingerückt werden mit der Tastenkombination Ctrl + Shift + F

### Highcharts: Redundanten code in `chart.series` vermeiden
In `chart.plotOptions` können allgemeine Regeln für alle `series` definiert werden, auch für unterschiedliche Diagramm-Typen. Bei den einzelnen `series` müssen dann nur noch explizite Abweichungen aufgeführt werden (im Bsp. unten z.B. `type`, `color` und `visible: true`).

https://api.highcharts.com/highcharts/plotOptions

    plotOptions: {
      line: { //alle Linien...
        index: 1, // ...vor den Balken darstellen
        visible: false, // ...default: nicht sichtbar
        yAxis: 1, // ...auf der rechten y-Achse abbilden
      },
      column: { //alle Balken...
        pointPadding: 0, // ...Abstand zwischen Balken: 0
        borderWidth: 0, // ...Rand-Breite: 0
        index: 0, // ...hinter den Linien darstellen
        visible: false, // ...default: nicht sichtbar
        yAxis: 0, // ...auf der linken y-Achse abbilden
      }
    },

### Zahlen formatieren mit `Highcharts.NumberFormat`
    Highcharts.numberFormat(number, decimals [, decimalPoint] [, thousandsSep])
`number:` Gib die zu formatierende Zahl an. Diese wird bspw. mit `this.value` abgerufen.  
`decimals:` Definiert die Anzahl der angezeigten Nachkommastellen.  
`decimalPoint:` Legt das zu verwendende Dezimaltrennzeichen fest.  
`thousandsSep:` Legt das zu verwendende Tausendertrennzeichen fest.

**Beispiel:**  

    Highcharts.numberFormat(this.value, 1, '.', '') 
 
Die Zahl wird mit einer Nachkommastelle angezeigt, hat als Dezimaltrennzeichen einen Punkt und kein Tausendertrennzeichen.
