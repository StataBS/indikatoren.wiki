### Problem:
Bei Bar Charts mit Konfidenzintervallen sind die Konfidenzintervalle in einer separaten Series definiert. Es braucht eine Anpassung des Tooltips, damit sowohl der Wert der Säule und der Konfidenzintervalle in einem Tooltip abgebildet werden. 

### Lösung:

    "series": [
      { index:0,
        "color": "#008AC3",
        "tooltip": {
          "pointFormatter": function () {
              var tooltip = '<span style="color:' + this.series.color + '">\u25CF</span> ' + this.series.name + ': <b>' + 
    Highcharts.numberFormat((this.y), 1) + '%</b>';
              
              // Find the corresponding error bar point
              var errorBarPoint = this.series.chart.series.find(function (series) {
                  return series.options.index === 1; // Assuming the error bar series has index 1
              }).points[this.index];
              
              if (errorBarPoint) {
                  tooltip += ' (95%-Vertrauensintervall: <b>' + Highcharts.numberFormat((errorBarPoint.low), 1) + '%</b> - <b>' + 
    Highcharts.numberFormat((errorBarPoint.high), 1) + '%</b>)';
              }

              return tooltip;
          }
      }
    }, 
      {"index": 1,
        "type": "errorbar",
        "enableMouseTracking": false,
       },
     ],


![image](https://github.com/StataBS/indikatoren/assets/148751609/5b966447-5df7-4eba-833a-71fe4e01c5c2)
