# Hierarchies for Relations and Concepts
## Hierarchy Overview
In the Gui we offer the use of Hierarchies for sorting and grouping Concepts and Relations.  
These Hierarchies are build from the following classes in the
### GUI
* HierarchyView.java
    * EditableHierarchyView.java

* HierarchyEntryLayout.java 
    * EditableHierarchyEntryLayout.java  
     
* HierarchyEntryLayoutFactory.java

### Domain
* HierarchyManager
* HierarchyNode

See section (TODO: ADD REF TO SECTION) for more Details

Feature List:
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
* Emitted Events:
    * NodeAddRequestedEvent
    * DeleteHierarchyObjectRequestedEvent
    * GridUpdateRequestedEvent
    * EditorRequestedEvent

