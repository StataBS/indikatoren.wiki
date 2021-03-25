Wenn Datenreihen trotz fehlender Werte (sum==0) in der Legende angezeigt werden sollen, können sie bspw. auf visible = false gesetzt werden via:


    "chart": {
      events: {
        load: function () {

          //set series in legend to visible=false if a series has no values (sum==0)
          this.series.forEach(function (s, i) {
            var sum = 0;
            s.data.forEach(function (p, j) {
              sum += p.y;
            });
            if (sum == 0) s.hide();
          });
        }
      },
    },


Bsp-Indikator: 6424