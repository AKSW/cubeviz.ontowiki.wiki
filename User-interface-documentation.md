Here we will give you an overview about the main parts of CubeViz's user interface.

## Left Sidebar

Lets start with the left sidebar, the main entry point to start CubeViz. Furthermore, it provides a facet-oriented search to select the data you want. The main structure is, from top to the bottom:

* dataset selection
* slice selection
* attribute selection
* measure selection
* dimension selection
* two buttons: 
  * left button provides a link to share the dataselection with other people
  * right button leads to the visualization or updates it

For a real world example, please have a look here:

![](https://raw.github.com/wiki/AKSW/cubeviz.ontowiki/images/LeftSidebar.png)

If you want to change, for instance, one of the dimension selection, you have to click to the related **change**-button of a dimension. That leads you to a window, which provides a dimension element selection. The following screenshot illustrates an example:

![](https://raw.github.com/wiki/AKSW/cubeviz.ontowiki/images/DimensionElementDialog.png)

It provides you the possibility to configure the element which is related to the clicked link. In the illustration it was the dimension **year**. In the window you see on top the title and description text of the according element, below are four buttons:

* _select all_ and _deselect all items_
* sort by _alphabet_ and _check status_

These buttons helps you to do not get lost by sorting the elements and de-/select them. Below these buttons there is the main part of the window: the element list. There is one entry for one element with its title. If you hover over one entry, you will see its URI as tool tip. 

Below the list of entries there are two button on the right side. The Cancel button closes the window without change the dataselection, but the other one will update the dataselection according to what you changed here.