
<title>Brushing Example</title>
<link rel="stylesheet" type="text/css" href="../d3.parcoords.css">
<link rel="stylesheet" type="text/css" href="style.css">
<script src="lib/d3.min.js"></script>
<script src="lib/d3.svg.multibrush.js"></script>
<script src="../d3.parcoords.js"></script>
<div id="example" class="parcoords" style="width:960px;height:200px;"></div>
<p>Loads an external <a href="data/cars.csv">csv file</a>, creates a custom <a href="https://github.com/mbostock/d3/wiki/Quantitative-Scales#wiki-quantitative">quantitative color scale</a> using <a href="http://bl.ocks.org/3014589">L*a*b interpolation</a>, and enables brushing.

<p>
  <label for="sltBrushMode">Brush mode:</label>
  <select id="sltBrushMode">
  </select>
  <label id="lblPredicate" for="sltPredicate">Predicate:</label>
  <select id="sltPredicate">
    <option>AND</option>
    <option>OR</option>
  </select>
  <button id="btnReset">Reset Brushes</button>
</p>

<p id="pStrums" style="visibility: hidden;">Strumming is a 2D selection brushing method, also called pinches by Alfred Inselberg.
You start a strum be clicking and dragging within one of the segments (area between two axes).
After releasing the mouse button, the selection will contain all lines that pass through all of the active strums.



<script>
// quantitative color scale
var blue_to_brown = d3.scale.linear()
  .domain([9, 50])
  .range(["steelblue", "brown"])
  .interpolate(d3.interpolateLab);

var color = function(d) { return blue_to_brown(d['economy (mpg)']); };

var parcoords = d3.parcoords()("#example")
    .color(color)
    .alpha(0.4);

parcoords.tickFormat['cylinders'] = function(d) {
  return {
    3: "Three",
    4: "Quatro",
    5: "5",
    6: "Six",
    7: "7-Seven",
    8: "Eight"
  }[d]
};
// load csv file and create the chart
var data = d3.csv.parse("name,economy (mpg),cylinders,displacement (cc),power (hp),weight (lb),0-60 mph (s),year\n\
AMC Ambassador Brougham,13,8,360,175,3821,11,73\n\
AMC Ambassador DPL,15,8,390,190,3850,8.5,70\n\
AMC Ambassador SST,17,8,304,150,3672,11.5,72\n\
AMC Concord DL 6,20.2,6,232,90,3265,18.2,79\n\
AMC Concord DL,18.1,6,258,120,3410,15.1,78\n\
AMC Concord DL,23,4,151,,3035,20.5,82\n\
AMC Concord,19.4,6,232,90,3210,17.2,78\n\
AMC Concord,24.3,4,151,90,3003,20.1,80\n\
AMC Gremlin,18,6,232,100,2789,15,73\n\
AMC Gremlin,19,6,232,100,2634,13,71\n\
AMC Gremlin,20,6,232,100,2914,16,75\n\
AMC Gremlin,21,6,199,90,2648,15,70\n\
AMC Hornet Sportabout (Wagon),18,6,258,110,2962,13.5,71\n\
AMC Hornet,18,6,199,97,2774,15.5,70\n\
AMC Hornet,18,6,232,100,2945,16,73\n\
AMC Hornet,19,6,232,100,2901,16,74\n\
AMC Hornet,22.5,6,232,90,3085,17.6,76\n\
AMC Matador (Wagon),14,8,304,150,4257,15.5,74\n\
AMC Matador (Wagon),15,8,304,150,3892,12.5,72\n\
AMC Matador,14,8,304,150,3672,11.5,73\n\
AMC Matador,15,6,258,110,3730,19,75\n\
AMC Matador,15.5,8,304,120,3962,13.9,76\n\
AMC Matador,16,6,258,110,3632,18,74\n\
AMC Matador,18,6,232,100,3288,15.5,71\n\
AMC Pacer D/L,17.5,6,258,95,3193,17.8,76\n\
AMC Pacer,19,6,232,90,3211,17,75\n\
AMC Rebel SST,16,8,304,150,3433,12,70\n\
AMC Spirit DL,27.4,4,121,80,2670,15,79\n\
Audi 100 LS,20,4,114,91,2582,14,73");

  var min = d3.min(data, function(d) {
    return d['weight (lb)'];
  });
  var max = d3.max(data, function(d) {
    return d['weight (lb)'];
  });
  var weightLog = d3.scale.log().domain([min, max]).range([200 - parcoords.margin().top - parcoords.margin().bottom, 1]);
  parcoords.yscale['weight (lb)'] = weightLog;
  parcoords.tickFormat['weight (lb)'] = function(d){
    return d;
  };

  parcoords
    .data(data)
    .hideAxis(["name"])
    .composite("darker")
    .render()
    .shadows()
    .reorderable()
    .brushMode("1D-axes");  // enable brushing
var sltBrushMode = d3.select('#sltBrushMode')

sltBrushMode.selectAll('option')
  .data(parcoords.brushModes())
  .enter()
    .append('option')
    .text(function(d) { return d; });

sltBrushMode.on('change', function() {
  parcoords.brushMode(this.value);
  switch(this.value) {
  case 'None':
    d3.select("#pStrums").style("visibility", "hidden");
    d3.select("#lblPredicate").style("visibility", "hidden");
    d3.select("#sltPredicate").style("visibility", "hidden");
    d3.select("#btnReset").style("visibility", "hidden");
    break;
  case '2D-strums':
    d3.select("#pStrums").style("visibility", "visible");
    break;
  default:
    d3.select("#pStrums").style("visibility", "hidden");
    d3.select("#lblPredicate").style("visibility", "visible");
    d3.select("#sltPredicate").style("visibility", "visible");
    d3.select("#btnReset").style("visibility", "visible");
    break;
  }
});

sltBrushMode.property('value', '1D-axes');

d3.select('#btnReset').on('click', function() {parcoords.brushReset();})
d3.select('#sltPredicate').on('change', function() {
  parcoords.brushPredicate(this.value);
});
</script>


