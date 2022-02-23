## Dickere 0-Linie

**Darf nur in Ausnahmefällen angewandt werden. Gemäss Formaler Redaktion (Stand 1.7.2021): "1 Pt-0-Linien sind nur erlaubt, wenn aufgrund des Farbverlaufs bei Grafiken mit negativem und positivem Wertebereich die Achse ansonsten nicht sichtbar ist"**


Wenn die y-Achse sowohl positive als auch negative Werte abdeckt kann die 0-Linie (oder z.B. auch die 100-Linie bei indexierten Grafiken) zur besseren Orientierung hervorgehoben werden:

    yAxis:{
        plotLines: [{
            color: '#B9CFD7',
            value: 0,
            width: 2
        }]
    }

![9022](https://user-images.githubusercontent.com/20966212/85698601-1c78e700-b6db-11ea-9a09-3f97f860ed5b.png)

Bsp. https://statabs.github.io/indikatoren/chart-details.html?id=9022