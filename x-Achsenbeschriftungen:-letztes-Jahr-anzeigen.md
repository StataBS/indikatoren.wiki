**Problem:** Auf der x-Achse wird aus Platzgründen nur jedes zweite Jahr angeschrieben, trotzdem soll immer das aktuellste Jahr beschriftet sein. Wenn das erste Jahr gerade und das letzte ungerade ist (oder umgekehrt) funktioniert das nicht:

**vorher:**  
![grafik](https://user-images.githubusercontent.com/20966212/82816559-a7c44a00-9e9b-11ea-87ce-33d279f0d716.png)

**nachher**  
![grafik](https://user-images.githubusercontent.com/20966212/82816607-bca0dd80-9e9b-11ea-9d3f-c2fa1ae8a0f2.png)



    //starte Beschriftung immer rechts

    //Variante 1: Anzahl Labels (z.B. 10 Jahre) fix definiert, auch beim zoomen
    xAxis: {
      type: "category", /* ausprobieren, ob "category" oder nicht - hat Auswirkung auf den Abstand der letzten Jahreszahl zu rechten Rand */
      tickPositioner: function () {
        var maxlabels = 10,
          ext = this.getExtremes(),
          i = Math.round(ext.max),
          interval = Math.round((i - ext.min)/maxlabels),
          pos = [i];
        while (i >= ext.min) pos.unshift(i = i - interval);
        return pos;
      }
    },


    //Variante 2: für beliebige, fixe Intervalle (unschön beim zoomen): 

	xAxis: {
		tickPositioner: function () {
			var interval = 2,
				ext = this.getExtremes(),
				i = ext.dataMax,
				pos = [i];
			while (i >= ext.dataMin) pos.unshift(i = i - interval);
			return pos;
		}
	},

**Beispiel**  
https://statabs.github.io/indikatoren/chart-details.html?hideHeader=false&id=5793
