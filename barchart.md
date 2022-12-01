## barchart
Ik heb een barchart van d3 gemaakt waarbij je kan kiezen tussen aantal winst of aantal pole position gehaald. Het werkt wel alleen ik heb een hover pointer niet kunnen fixen waardoor ik dat heb weg gehaald.

Hieronder zie je de code dat ik heb gebruikt.
```
function updateChart(idNumber) {
  idNumber = Number(idNumber);
  const dataSet = filterData(idNumber);
  drawChart(dataSet);
}

function filterData(idNumber) {
  const dataSet = [
    { id: 1, driver: 'VER', winst: 15 },
    { id: 1, driver: 'LEC', winst: 3 },
    { id: 1, driver: 'PER', winst: 2 },
    { id: 1, driver: 'RUS', winst: 1 },
    { id: 1, driver: 'SAI', winst: 1 },
    { id: 2, driver: 'VER', winst: 5 },
    { id: 2, driver: 'LEC', winst: 3 },
    { id: 2, driver: 'PER', winst: 3 },
    { id: 2, driver: 'RUS', winst: 4 },
    { id: 2, driver: 'SAI', winst: 2 },
  ];

  return dataSet.filter((d) => d.id === idNumber);
}

function drawChart(dataSet) {
  const chartWidth = 550;
  const chartHeight = 300;

  const xScale = d3
    .scaleLinear()
    .domain([0, d3.max(dataSet, (d) => d.winst)])
    .range([0, chartWidth]);

  console.log(dataSet);

  const yScale = d3
    .scaleBand()
    .domain(d3.map(dataSet, (d) => d.driver))
    .range([0, chartHeight])
    .paddingInner(0.05);

  d3.select('#bars')
    .selectAll('rect')
    .data(dataSet)
    .join('rect')
    .transition()
    .duration(500)
    .attr('height', yScale.bandwidth() - 20)
    .attr('width', (d) => xScale(d.winst))
    .attr('y', (d) => yScale(d.driver))
    .attr('rx', 5);

  // const bars = d3.select('#bars').selectAll('g').data(dataSet).join('g');

  // bars
  //   .append('text')
  //   .attr('y', (d) => yScale(d.driver) + yScale.bandwidth() / 2)
  //   .attr('x', (d) => xScale(d.winst) + 20)
  //   .text((d) => d.winst);

  d3.select('#labels')
    .selectAll('text')
    .data(dataSet)
    .join('text')
    .attr('y', (d) => yScale(d.driver))
    .text((d) => d.driver);
}

window.addEventListener('DOMContentLoaded', (e) => {
  d3.selectAll('button').on('click', (e) => updateChart(e.target.value));
  updateChart(1);
});
```