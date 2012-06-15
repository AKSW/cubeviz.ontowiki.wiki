# User Workflows
## Workflow for selecting data from particular data set
Select appropriate "Knowledge base" from OW -> CubeViz Module is loaded -> Workflow for Select Data* -> Press "Select Data" Button -> redirect to CubeViz Component (chart visualization part).

## Workflow for Select Data*
Select DataStructure -> Select DataSet -> Select Dimensions and Measures -> for each dimension select dimension components -> define options for Dimensions and Measures (if not - default will be used)

If DSD is defined - all of the defined dimensions and measures should be selected (we can select it programmatically and just let user select components). Select dimensions by selecting datastructure definitions. DSD should have specification on how many elements user should select (at least one for each dimension for instance).

## Workflow for receiving data by the application via AJAX calls
CubeVizModule.js -> Backend -> Ajax.js -> Adapter.js -> Main.js

# Application WorkFlows
## Workflow for "CubeViz Module is loaded"
+ CubevizModule.php reads link file and renders CubeVizModule.phtml
+ CubeVizModule.phtml includes CubeVizModule.js
+ CubeVizModule.js loads info from link file to the UI and bind events to UI with underlying logic.

## Workflow for "Select appropriate 'Knowledge base' from OW"
+ Select a knowledge base from drop-down box of the OW interface (light-ui)
+ If knowledge base meet conditions described in shouldShow(); in the CubeVizModule.php - show Module itself.