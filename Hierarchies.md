# Hierarchies for Relations and Concepts
### Content
[Hierarchy Overview](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#design)  
[Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#design) 
[Feature List](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#feature-list)  


***

## Hierarchy Overview
In the Gui we offer the use of Hierarchies for sorting and grouping Concepts and Relations.  
These Hierarchies are build from the following classes in the
### GUI
* [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java)
    * [EditableHierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/EditableHierarchyView.java) 
* [HierarchyEntryLayout](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayout.java)
    * [EditableHierarchyEntryLayout](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/EditableHierarchyEntryLayout.java) 

* [HierarchyEntryLayoutFactory](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayoutFactory.java)
### Domain
* HierarchyManager
* HierarchyNode

See section [Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#design) for more Details
*** 
# Feature List:
* Drag and Drop on to Concepts and Relations in editors
* Rearranging by drag and drop
* If dropped on other element the element is added as a sub component of the drop target
* Searching of the Hierarchy
    * Search reduces the elements in the Hierarchy to matching elements
    * Using '|' offers the possibility of combining search terms
* Adding elements can be done through a "Add Node" button
    * The button is on click replaced by a text field
    * The text field is replaced by the button on enter press or loss focus for the text field
* Elements that are not default Concepts and Relations can be deleted
* All default Elements can not be deleted
* Additionally created separator nodes via the Add Button currently can only be deleted when they have no children
* Default Elements can not be Edited
### Emitted Events
    NodeAddRequestedEvent
    DeleteHierarchyObjectRequestedEvent
    GridUpdateRequestedEvent
    EditorRequestedEvent

# Use of Vaadin components
In GUI we use a [TreeGrid](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html) for most of the features the Hierarchy offers.
Enabling of automatic construction of HierarchyEntryLayouts is done trough [TreeGrid.addComponentHierarchyColumn](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html#addComponentHierarchyColumn-com.vaadin.flow.function.ValueProvider-)
# Design
## Gui Component Design

## Hierarchy Domain Design