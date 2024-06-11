## Legende: Series-Name als Titel

**Erklärung:**
Vorangestellte Legenden-Texte sollen direkt aus den Namen der Datenreihen (TSV-Spalten Titel) geholt werden, z.B. bei redundanten Textteilen für mehrere Jahre.

**Beispiel:**

![9022](https://user-images.githubusercontent.com/20966212/85698601-1c78e700-b6db-11ea-9a09-3f97f860ed5b.png)

**Lösung:**
Legenden-Titel wird via `chart.events.load` bearbeitet (`this.legend.title.attr({text: ...})`). 
Namen der Datenreihen sind abrufbar unter `this.series[...].name`. 
Für den Legenden-Titel wird der zweite Teil, für die Items nur die ersten Teile der Namen verwendet (`.slice(...).toString()`).

    chart: {
      events: {
        load: function () {
          //add and move legend title (get it from series names)
          this.legend.title
            .attr({
              text:
                this.series[0].name.split(" ").slice(-1).toString() //holt 'Wöchentlich' aus '2015 Wöchentlich'
                + ':<br>'
                + this.series[11].name.split(" ").slice(-1).toString() //holt 'Kumuliert' aus '2020 Kumuliert'
                + ' (rechte Skala):'
            })
            .translate(-140, 8); //move -140 to the left and 8 down
        }
      }
    },
    legend: {
      title: {
        text: '-<br>-', //pro <br> in chart.events.load ein <br> hier als Platzhalter, sonst springt die Legende beim anklicken
        style: {
          fontWeight: 'normal',
          lineHeight: 18
        }
      },
      labelFormatter: function () {
        return this.name.split(" ").slice(0, 1).toString();  //holt z.B. '2015' aus '2015 Wöchentlich'
      },
    }

Bsp. https://statabs.github.io/indikatoren/chart-details.html?id=9022
Bsp. https://statabs.github.io/indikatoren/chart-details.html?id=15653