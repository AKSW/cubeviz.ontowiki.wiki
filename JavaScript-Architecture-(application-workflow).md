Main files, involved into the JS code execution:     
├── static      
│   ├── javascript     
│   │   ├── frontend     
│   │   │   ├── CubeVizInterface.js     
│   │   │   ├── CubeVizModule.js      
│   │   │   └── org      
│   │   │       └── aksw      
│   │   │           └── CubeViz      
│   │   │               └── Module      
│   │   │                   ├── Adapter.js       
│   │   │                   ├── Ajax.js       
│   │   │                   └── Main.js       
│   ├── pages       
│   │   └── CubeVizModule.phtml       
│   └── templates      
│       └── CubeVizModuleTemplates.phtml        

First OW renders CubeVizModuleTemplates.phtml. All libraries and main module js file are included inside this .phtml file. The main script file for the CubeViz Data Selection Module is CubeVizModule.js.
## CubeVizModule.js 
Initialize the module from the one of configurations, that is received from back-end.
Has got all the event processing logic (.bind() functions) - getting dimensions, measures etc. from the back-end and rebinding interface elements. Also, changing arrays of selected elements in the Main.js unit.

## org/aksw/CubeViz/Module/Main.js
This object (unit) contains controller. Mainly functions for rendering view and connecting events to the interface elements.

## org/aksw/CubeViz/Module/Adapter.js
Used for data transformation, received from the back-end.

## org/aksw/CubeViz/Module/Ajax.js
Contain AJAX requests to the backend.

## Workflow for receiving data by the application via AJAX calls
CubeVizModule.js -> Backend -> Ajax.js -> Adapter.js -> Main.js