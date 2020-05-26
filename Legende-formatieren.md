**Problem**: Die Legendeneinträge sind alle untereinander angeordnet, obwohl es eigentlich genügend Platz hätte, um sie in zwei Spalten anzuordnen. Dies ist vor allem dann der Fall, wenn mindestens ein Legendeneintrag sehr lang ist. Die Breite der Legendeneinträge wird dem längsten Eintrag angepasst und ist für alle einheitlich. 

vorher:  
![image](https://user-images.githubusercontent.com/42339363/82870768-caed0900-9f30-11ea-9ca2-19d897a7d1e6.png)

nachher:  
![image](https://user-images.githubusercontent.com/42339363/82870685-ad1fa400-9f30-11ea-8c98-04bbb7899099.png)

    "legend": {
      enabled: true,
      layout: "horizontal",
      verticalAlign: "top",
      align: "left",
      itemWidth: 100,
      width: 220,
      itemStyle: {
        textOverflow: "none",
        whiteSpace: "nowrap"
      }
    },

`width` gibt die Breite der gesamten Legende an.  
`itemWidth` gibt die Breite der einzelnen Legendeneinträge an. Um die Legendeneinträge in x Spalten anzuordnen sollte dieser Wert x-mal in width Platz haben. Je kleiner diese beiden Werte gewählt werden, desto näher sind die Legendeneinträge beieinander.  
`textOverflow: "none"` sorgt dafür, dass die Legendeneinträge nicht abgeschnitten werden. Dafür werden sie umgebrochen.  
`whiteSpace: "nowrap"` sorgt schliesslich dafür, dass die Legendeneinträge nicht umgebrochen werden.  
