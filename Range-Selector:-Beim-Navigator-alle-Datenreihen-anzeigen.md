### Problem:
Im Navigator (kleine Grafik unterhalb der Grafik) wird per Default nur die erste Datenreihe angezeigt.  
![image](https://user-images.githubusercontent.com/42339363/128701688-5cadb975-d937-4864-80e3-338f8f3ee295.png)

### Ziel:
Alle Datenreihen im Navigator anzeigen lassen.  
![image](https://user-images.githubusercontent.com/42339363/128701943-2e8ce0b6-cf0d-40b6-a64c-0318401396a1.png)

### Lösung:
    "plotOptions": {
        "series": {
            showInNavigator: true
        }
    }

oder: 

    series: [
        {
          showInNavigator: true
        },
        {
          showInNavigator: true
        }
       ]

