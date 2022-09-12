**Problem:**  
Bei einer Kombination von `type: scatter` und `type: column` ist kein shared tooltip möglich. Das liegt daran, dass der shared tooltip nur für Datenreihen mit geordneten Daten (nicht für pie, scatter, flag) funktioniert.  
<img alt="image" src="https://user-images.githubusercontent.com/42339363/189621982-69e34b1e-b931-4b8c-b134-1f851d9a4bde.png">

**Lösung bzw. Workaround:**  
Für die Datenreihe, welche mit Punkten dargestellt werden soll, `type: line` anstatt `type: scatter` wählen. Mittels `lineWidth: 0` die Verbindungslinie zwischen den Punkten ausblenden und mit `marker:{enabled: true}` die Punkte anzeigen lassen. Beim Mouseover würde die Linie trotzdem noch dargestellt werden, weshalb es zusätzlich noch `states: {hover: {enabled: true, lineWidthPlus: 0}}` braucht.

```
      "series": {
        lineWidth: 0,
      }
```
```
"series": [
{
        "color": "#000000",
        "type": "line",
        "marker": {
          "enabled": true,
          symbol: "diamond",
          radius: 6,
        },
        legendIndex: 5,
        "states": {
          "hover": {
            "enabled": "true",
            "lineWidthPlus": 0
          }
        }
      },
   ],
```
<img alt="image" src="https://user-images.githubusercontent.com/42339363/189625949-1b0fe98a-45ac-4b8e-b230-3b92ae812cbb.png">
