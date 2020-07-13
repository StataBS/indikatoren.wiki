### Problem:  
Werte, welche alle aus derselben Spalte des tsv stammen und dort als Dezimalzahlen dargestellt sind, sollen im Tooltip unterschiedlich formatiert sein (Prozent- vs. Dezimalzahl, Anzahl Nachkommastellen, Tausendertrennzeichen, Einheit, etc.).  

![image](https://user-images.githubusercontent.com/42339363/87339446-e8a91880-c546-11ea-94d0-ea4f7815cd27.png)
![image](https://user-images.githubusercontent.com/42339363/87339707-4b021900-c547-11ea-9963-75f11fbc5fc4.png)

### Lösung:
    data: {
      seriesMapping: [
        { x: 5, Wohnviertel: 8, y: 9, Wert: 4 }
      ],
     }
    tooltip: {
      padding: 0,
      useHTML: true,
      formatter: function () {
        var w;
        if ((this.point.name == 'Altersquotient') || (this.point.name == 'Jugendquotient')) {
          w = Highcharts.numberFormat((this.point.Wert * 100), 1);
        }
        else if (this.point.name == 'Baujahr&nbsp;Wohngebäude') {
          w = Highcharts.numberFormat((this.point.Wert), 0, '.', '');
        }
        else if ((this.point.name == 'Fläche&nbsp;pro&nbsp;Wohnung') || (this.point.name == 'Wohnfläche&nbsp;pro&nbsp;Kopf')) {
          w = Highcharts.numberFormat((this.point.Wert), 1) + ' m²';
        }
        else if ((this.point.name == 'Vermögenssteuer') || (this.point.name == 'Einkommenssteuer')) {
          w = Highcharts.numberFormat((this.point.Wert), 0) + ' Fr.';
        }
        else if (this.point.name == 'Arbeitsplätze&nbsp;pro&nbsp;Kopf') {
          w = Highcharts.numberFormat((this.point.Wert), 2);
        }
        else {
          w = Highcharts.numberFormat((this.point.Wert * 100), 1) + '%';
        }
        return "" +
          '<div class="tev" style= "display: block; background-color: #fff; padding:9px; margin-left: 1px; margin-top: 1px;">' +
          '<span style="font-size: 10px">' + this.key.replace(/&nbsp;/g, "\u00A0").replace(/-/g, "") + '</span><br/>' +
          '<span style="color:' + this.point.color + '">\u25CF</span> ' + this.point.Wohnviertel + ': Wert <b>' + w + ' </b>Rang <b>' + 
           this.point.y + '</b><br/>' + '</div>';
      }
    },
### Erklärung:  
Es wird eine Variable w initialisiert. Dieser wird nun abhängig von der Kennzahl (Altersquotient, Vermögenssteuer, Baujahr, etc.) der formatierte Wert (mittels Highcharts.numberFormat) und eine allfällige Einheit zugewiesen. Mit `return` wird schliesslich der Tooltip (inkl. Variable w) ausgegeben.