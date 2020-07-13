### Problem:  
Werte, welche alle aus derselben Spalte des tsv stammen und dort als Dezimalzahlen dargestellt sind, sollen im Tooltip unterschiedlich formatiert sein (Prozent- vs. Dezimalzahl, Anzahl Nachkommastellen, Tausendertrennzeichen, Einheit, etc.).  

![image](https://user-images.githubusercontent.com/42339363/87341660-4b4fe380-c54a-11ea-8e07-69104f9e56a9.png)
![image](https://user-images.githubusercontent.com/42339363/87341747-69b5df00-c54a-11ea-8cf7-9e959eeff640.png)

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
Es wird eine Variable w initialisiert. Dieser wird nun abhängig von der Kennzahl (Altersquotient, Vermögenssteuer, Baujahr, etc.) der formatierte Wert (mittels [Highcharts.numberFormat](https://github.com/StataBS/indikatoren/wiki/Tipps-&-Tricks#zahlen-formatieren-mit-highchartsnumberformat)) und eine allfällige Einheit zugewiesen. Mit `return` wird schliesslich der Tooltip (inkl. Variable w) ausgegeben.