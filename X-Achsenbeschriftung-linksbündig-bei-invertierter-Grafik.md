**Problem:** Bei einer vertikalen X-Achse mit linksbündiger X-Achsenbeschriftung, verschiebt sich der Graf ebenfalls ganz nach links.

**vorher:** 

![vorher](https://user-images.githubusercontent.com/42381469/86726787-267bdd80-c02b-11ea-8509-019fd27eb593.JPG)

**nachher:** 

![nachher](https://user-images.githubusercontent.com/42381469/86726658-0cda9600-c02b-11ea-8729-25dc273d3c6b.JPG)


	xAxis: {  
        "labels": {
            align: 'left',
            reserveSpace: true,
            x: -4,
        }
    },

### Erklärung:

`reserveSpace` gibt der X-Achsenbeschriftung den nötigen Raum.

`x` ermöglicht einen Abstand zwischen der X-Achsenbeschriftung und der X-Achse
 
