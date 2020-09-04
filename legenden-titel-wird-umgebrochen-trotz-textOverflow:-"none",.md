Mit Highcharts 8 werden Legenden-Titel offenbar neu maximal so breit dargestellt wie legend.width

Ist der Titel länger, wird er umgebrochen, auch wenn 

    title: {
        style: {
            textOverflow: "none",
            whiteSpace: "nowrap",
        }
    },

Funktioniert hat bislang nur das einfügen von geschützten Leerschlägen (&nbsp;): 

    text: 'Verfügbare Zimmer:<br/>Nettozimmerauslastung&nbsp;(rechte&nbsp;Skala):',
				

Bsp: https://statabs.github.io/indikatoren/chart-details.html?id=6539 