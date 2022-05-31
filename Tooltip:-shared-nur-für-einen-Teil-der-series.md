Shared Tooltip für z.B. 3 von 4 Datenreihen einrichten, inkl. Summe dieser drei.

![grafik](https://user-images.githubusercontent.com/20966212/171175504-68b32f8d-5a71-480b-ae05-f599cd2a1d6d.png)


    "series": [
      { "color": "#73ba7c", "index": 3, legendIndex: 0, stacking: true }, 
      { "color": "#FABD24", "index": 2, legendIndex: 1, stacking: true }, 
      { "color": "#923F8D", "index": 1, legendIndex: 2, stacking: true }, 
      { "color": "#999999", "index": 0, legendIndex: 3, stacking: false, type: "line", zIndex: 100 }
    ],
    "tooltip": {
      formatter() {
        if (this.series.userOptions.stacking == true) { //nur für series mit stacking: true
          const series = this.series.chart.series;
          let tooltip = ""
          let s = 0
          series.forEach(series => {
            if (series.userOptions.stacking == true) { //nur für series mit stacking: true
              series.setState('hover'); //"aktiviere" alle series
              series.points.forEach(point => {
                if (point.x === this.x) {
                  tooltip += `<span style="color:${point.color}">\u25CF</span> ${point.series.name}:</span> <b> ${Highcharts.numberFormat(point.y, 0, ",", " ")} </b><br>`;
                  s += point.y;
                }
              })
            }
          },
          )
          return '<span style="font-size: 10px">Alter: ' + this.x +
            '</span><br>' + tooltip + '<span style="opacity: 0">\u25CF</span> Total Veranlagungen: <b>' + Highcharts.numberFormat(s, 0, ",", " ") + '</b>';
        } else {
          return '<span style="font-size: 10px">Alter: ' + this.x +
            '</span><br><span style="color:' + this.color + '">●</span> ' + this.series.name + ': <b>'
            + Highcharts.numberFormat(this.y, 0, ",", " ") + '</b><br/>';
        }
      }
    }

Bsp: https://statabs.github.io/indikatoren/chart-details.html?hideHeader=false&id=6898