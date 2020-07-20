### Problem:  
Werte, welche alle aus derselben Spalte des tsv stammen und dort als Dezimalzahlen mit mehreren Nachkommastellen dargestellt sind, sollen im Tooltip unterschiedlich formatiert sein (Prozent- vs. Dezimalzahl, Anzahl Nachkommastellen, Tausendertrennzeichen, Einheit, etc.).  

![image](https://user-images.githubusercontent.com/42339363/87341660-4b4fe380-c54a-11ea-8e07-69104f9e56a9.png)
![image](https://user-images.githubusercontent.com/42339363/87341747-69b5df00-c54a-11ea-8cf7-9e959eeff640.png)

### Lösung:
		tooltip: {
			padding: 0,
			useHTML: true,
			formatter: function () {

				//individual units and numberFormat in tooltips, depending on series name
				var w, d = undefined, e = '', f = 1, t = ' ';
				switch (this.point.name) {
					case 'Altersquotient':
					case 'Jugendquotient':
						d = 1; f = 100; break;
					case 'Baujahr&nbsp;Wohngebäude':
						d = 0; t = ''; break;
					case 'Fläche&nbsp;pro&nbsp;Wohnung':
					case 'Wohnfläche&nbsp;pro&nbsp;Kopf':
						d = 1; e = ' m²'; break;
					case 'Vermögenssteuer':
					case 'Einkommenssteuer':
						d = 0; e = ' Fr.'; break;
					case 'Arbeitsplätze&nbsp;pro&nbsp;Kopf':
						d = 2; break;
					case (this.point.name.match(/anteil|quote/i) || {}).input:
						d = 1; e = '%'; f = 100; t = ' '; break;
				}
				w = Highcharts.numberFormat((this.point.Wert * f), d, ',', t) + e;

				//fix html xAxis labels rendered above tooltip, see http://jsfiddle.net/g2j344z4/19/ 
				//replace "&nbsp;" by "\u00A0" to control line breaks in SVG without using html
				return "" +
					'<div style= "display: block; background-color: #fff; padding:9px; margin-left: 1px; margin-top: 1px;">' +
					'<span style="font-size: 10px">' + this.point.Wohnviertel + '</span><br/>' +
					this.key.replace(/&nbsp;/g, "\u00A0").replace(/-/g, "") + ': <b>' + w + ' </b> (Rang <b>' + this.point.y + '</b>)<br/>' +
					'</div>';
			}
		},

### Erklärung:  
Abhängig vom Namen der Datenreihe `this.point.name` wird der Tooltip-Wert `this.point.Wert` anders formatiert (siehe [Highcharts.numberFormat](https://github.com/StataBS/indikatoren/wiki/Tipps-&-Tricks#zahlen-formatieren-mit-highchartsnumberformat)) und eine allfällige Einheit zugewiesen. Mit `return` wird schliesslich der angepasste Tooltip ausgegeben.