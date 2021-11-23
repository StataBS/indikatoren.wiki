**Problem**: Wenn bei tooltip useHtml: true eingestellt ist, dann wird dieser nicht richtig "vor" der Legende dargestellt, sondern "transparent".

![grafik](https://user-images.githubusercontent.com/20966212/143068483-343dff06-0c64-400d-9417-a916c92903a4.png)

**Lösung**: 

    tooltip: {
      useHTML: true,
      outside: true
    }


Bsp: 6165

![grafik](https://user-images.githubusercontent.com/20966212/143068573-d82ed25f-50e8-47d2-b433-a0f520b953f6.png)
