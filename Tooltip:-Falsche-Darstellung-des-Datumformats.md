## Tooltip: Falsche Darstellung des Datumformats 

**Problem:**  
Bei den Daten vor 1900 wurde die Jahresangabe des Datums nicht korrekt dargestellt: 

![image](https://user-images.githubusercontent.com/42339363/139100584-af01b1cb-21ea-41f3-b237-2d299d65af6a.png)

**Lösung:**

        tooltip: {
            xDateFormat: '%A, %e. %b. %Y',
        },

![image](https://user-images.githubusercontent.com/42339363/139102124-9d033a35-909b-4cbc-9239-b862e46662ab.png) 
