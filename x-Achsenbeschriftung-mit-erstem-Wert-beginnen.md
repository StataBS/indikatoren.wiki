## x-Achsenbeschriftung anpassen, beginnend mit erstem Wert

vorher:  
![grafik](https://user-images.githubusercontent.com/20966212/82808740-db4aa880-9e8a-11ea-96a8-aa506d463378.png)

nachher:  
![grafik](https://user-images.githubusercontent.com/20966212/82808846-19e06300-9e8b-11ea-8be3-ecf21622d555.png)

    xAxis: {
        tickInterval: 1,
        labels:{
            step: 2
        }
    }

### Erklärung:

`tickInterval` gibt an, wie das Intervall der „Ticks“, also der effektive Markierungen (welche bei unserem Chart-Design eh nicht angezeigt werden), an der Achse sein soll. Das kann theoretisch immer 1 sein.  
`labels: step` gibt das Intervall der angezeigten Labels der Ticks an, also dass, was wir in aller Regel eigentlich beeinflussen wollen.

Bsp: https://issue-1734--statabs-indikatoren-test.netlify.app/chart-details.html?id=7694
