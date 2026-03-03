## Tooltip: Mittelwert berechnen und shared tooltip als Tabelle formatieren

**Problem:** 
1. Im Tooltip soll ein automatisch berechneter Mittelwert über alle Datenreihen eingeblendet werden. 
2. Die Datenreihen sollen im shared-tooltip schön als Tabelle formatiert werden.

![6151](https://user-images.githubusercontent.com/20966212/85278326-18ec2280-b485-11ea-87ac-870279ca67b0.png)

**Lösung:**

    tooltip: {
        shared: true,
        useHTML: true, 
        followPointer: true,
        formatter: function () {
            var s = '<span style="font-size: 10px">' + this.points[0].key + '</span><table>', sum = 0;
            $.each(this.points, function (i, point) {
                s += '<tr><td><span style="color:' + point.color + '">\u25CF</span> ' + point.series.name + ':</td>'
                    + '<td style="text-align:right">&nbsp;<b>' + point.y + '</b></td>'
                    + '<td style="text-align:right">&nbsp;(' + Highcharts.numberFormat(point.percentage, 1) + '%)</td></tr>';
                sum += point.y * (i + 1);
            });
            s += '</table><br/>Mittelwert: <b>' + Highcharts.numberFormat(sum / this.points[0].total, 1) + '</b>'
            return s;
        },
    },

Bsp: https://statabs.github.io/indikatoren/chart-details.html?id=6151



***

**Alternative**

Falls nur die Summe berechnet werden soll:

![grafik](https://user-images.githubusercontent.com/20966212/143879507-639e3d18-cd63-4e42-b708-3060534392a4.png)

    tooltip: {
      shared: true,
      useHTML: true,
      followPointer: true,
      outside: true,
      headerFormat: "<table>",
      pointFormat: '<tr><td><span style="color:{series.color}">\u25CF</span> {series.name}:&nbsp;</td>'
        + '<td style="text-align:right">&nbsp;<b>{point.y}</b></td>'
        + '<td style="text-align:right">&nbsp;({point.percentage:,.1f}%)</td></tr>',
      footerFormat: '<tr><td><span style="color:transparent">\u25CF</span> Total: </td><td><b>{point.total:,.0f}</b></td></tr></table>',
    },

Bsp: https://statabs.github.io/indikatoren/chart-details.html?id=9368