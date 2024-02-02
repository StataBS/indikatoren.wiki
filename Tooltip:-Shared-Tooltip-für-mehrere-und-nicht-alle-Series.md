### Problem:
Bei Bar Charts mit Konfidenzintervallen sind die Konfidenzintervalle in einer separaten Series definiert. Es braucht eine Anpassung des Tooltips, damit sowohl der Wert der Säule und der Konfidenzintervalle in einem Tooltip abgebildet werden. 

### Lösung:

    "series": [
      {
        index: 0,
        "color": "#008AC3",
        "tooltip": {
          "pointFormatter": function () {
            var tooltip = '<span style="color:' + this.series.color + '">\u25CF</span> ' + this.series.name + ': <b>' + Highcharts.numberFormat((this.y), 1) + '%</b>';
            var errorBarPoint = this.series.chart.series[1].points[this.index]; // corresponding error bar point
            return tooltip + ' (95%-Vertrauensintervall: <b>' + Highcharts.numberFormat((errorBarPoint.low), 1) + '%</b> - <b>' + Highcharts.numberFormat((errorBarPoint.high), 1) + '%</b>)';
          }
        }
      }, /*Männer*/
      {
        "index": 1,
        "type": "errorbar",
        "tooltip": {
          "pointFormatter": function () {
            var parent = this.series.chart.series[0]; //corresponding parent series
            parent.setState('hover'); //"aktiviere" alle series
            var tooltip = '<span style="color:' + parent.color + '">\u25CF</span> ' + parent.name + ': <b>' + Highcharts.numberFormat((parent.points[this.index].y), 1) + '%</b>';
            var errorBarPoint = this.series.points[this.index];
            return tooltip + ' (95%-Vertrauensintervall: <b>' + Highcharts.numberFormat((errorBarPoint.low), 1) + '%</b> - <b>' + Highcharts.numberFormat((errorBarPoint.high), 1) + '%</b>)';
          },
        }
      },


![image](https://github.com/StataBS/indikatoren/assets/148751609/5b966447-5df7-4eba-833a-71fe4e01c5c2)

https://statabs.github.io/indikatoren/chart-details.html?id=6435
