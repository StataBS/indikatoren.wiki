## Zwei y-Achsen: Null-Linie immer auf gleicher Höhe

### Erklärung:

Wenn beide y-Achsen sowohl positive wie auch negative Werte abdecken, dann sollen die 0-Linie identisch, d.h. auf gleicher Höhe liegen.


![9022](https://user-images.githubusercontent.com/20966212/85698601-1c78e700-b6db-11ea-9a09-3f97f860ed5b.png)

### Lösung:
Gefunden auf: http://jsfiddle.net/gh/get/jquery/1.7.2/highslide-software/highcharts.com/tree/master/samples/highcharts/studies/alignthresholds/

Funktion, welche die Option `alignThresholds: true` für `chart` einführt. `alignTicks: true` muss ebenfalls gesetzt sein.

JS:

    /**
     * Experimental Highcharts plugin to implement chart.alignThreshold option. This primary axis
     * will be computed first, then all following axes will be aligned to the threshold.
     * Author: Torstein Hønsi
     * Last revision: 2016-11-02
     * http://jsfiddle.net/gh/get/jquery/1.7.2/highslide-software/highcharts.com/tree/master/samples/highcharts/studies/alignthresholds/
     */

    (function (H) {
      var Axis = H.Axis,
        inArray = H.inArray,
        wrap = H.wrap;

      wrap(Axis.prototype, 'adjustTickAmount', function (proceed) {
        var chart = this.chart,
          primaryAxis = chart[this.coll][0],
          primaryThreshold,
          primaryIndex,
          index,
          newTickPos,
          threshold;

        // Find the index and return boolean result
        function isAligned(axis) {
          index = inArray(threshold, axis.tickPositions); // used in while-loop
          return axis.tickPositions.length === axis.tickAmount && index === primaryIndex;
        }

        if (chart.options.chart.alignThresholds && this !== primaryAxis) {
          primaryThreshold = (primaryAxis.series[0] && primaryAxis.series[0].options.threshold) || 0;
          threshold = (this.series[0] && this.series[0].options.threshold) || 0;

          primaryIndex = primaryAxis.tickPositions && inArray(primaryThreshold, primaryAxis.tickPositions);

          if (this.tickPositions && this.tickPositions.length &&
            primaryIndex > 0 &&
            primaryIndex < primaryAxis.tickPositions.length - 1 &&
            this.tickAmount) {

            // Add tick positions to the top or bottom in order to align the threshold
            // to the primary axis threshold
            while (!isAligned(this)) {

              if (index < primaryIndex) {
                newTickPos = this.tickPositions[0] - this.tickInterval;
                this.tickPositions.unshift(newTickPos);
                this.min = newTickPos;
              } else {
                newTickPos = this.tickPositions[this.tickPositions.length - 1] + this.tickInterval;
                this.tickPositions.push(newTickPos);
                this.max = newTickPos;
              }
              proceed.call(this);
            }
          }
        } else {
          proceed.call(this);
        }
      });
    }(Highcharts));

    (function () {
      return {
        chart: {
          alignThresholds: true, //function above necessary
          alignTicks: true,

Bsp: 

https://statabs.github.io/indikatoren/chart-details.html?id=9022
