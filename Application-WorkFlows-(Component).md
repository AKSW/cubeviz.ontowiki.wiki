* entry point: localhost/cubeviz/?lC=default
* from link -> get selected data
* send AJAX to the controller to get observations for this selection
* Check what visualizations are available for received observations (json). Create a Charts.js Unit - load adapters with configs (pieChart.js, barChart.js etc.).
* Charts.js generates new HighCharts objects for every available chart visualization
* Ask user to choose one of available visualizations
* Show chart.
* Show panel that give user a possibility to change between different visualization types (bar, lines etc). 