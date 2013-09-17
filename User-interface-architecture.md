CubeViz has a certain architecture which is inspired by MVC pattern and [BackboneJs](http://backbonejs.org/#View). On this page you will find an overview about how CubeViz is integrate into OntoWiki and about its architecture.

## Integration into OntoWiki

![](https://raw.github.com/wiki/AKSW/cubeviz.ontowiki/images/ontoWikiUIAreas.png)

OntoWiki's standard theme is divided into three areas: the sidebar, head area and content area. The following description is related to OntoWiki 0.9.10.

#### Sidebar

It contains modules which were registered by components. CubeViz uses sidebar to register a module which provides an user interface to configure facets for the exploration.

#### Head Area

CubeViz add a couple of items to the main menu. Each item is basically a link to a certain area of CubeViz. 

#### Content Area

The part of OntoWiki is heavily used by each component. Here a component provides their user interfaces and interacts with an user. CubeViz uses this area to provide visualization and exploration tools.

## User Interface Illustrations

![](https://raw.github.com/wiki/AKSW/cubeviz.ontowiki/images/cubevizTwoPrimaryUserInterfaces.png)