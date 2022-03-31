# Hierarchies for Relations and Concepts
### Content
[Hierarchy Overview](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#design)  
[Use of Vaadin Components and Features](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#use-of-vaadin-components-and-features)  
[Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#design)  
[GUI Component Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#gui-component-design)  
[Hierarchy Domain Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#hierarchy-domain-design)  
[Feature List](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#feature-list)   
[Emitted Events](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#emitted-events) 

***


## Hierarchy Overview
<img align="right" src="https://user-images.githubusercontent.com/4548437/160854253-7ed2db2a-057b-4c9f-b0e7-a135006f27ba.png" width="420" height="350">
In the Gui we offer the use of hierarchies for sorting and grouping Concepts and Relations.  
The hierarchies are build to enable displaying Concepts and Relations and use Templates to provide a common design for
both types of hierarchies. The data is provided by the domain in form of a list of root nodes. The children contained in the  nodes provide the hierarchy. The list is used recursively to populate the View. Elements of the View can be dragged and dropped onto Vaadin elements where they are identified by their name. Drop targets have the task to discern if the dropped component is applicable to them. Updates are done through resetting the list of root nodes. On reset the view is then newly populated with the updated data. Extra steps have been implemented to keep expanded nodes expanded on refresh. The used Vaadin components do not provide this feature on their own. What they do provide is the option to reduce the content of the view to a selection of components. In the context of this the selection process is matching the node names to a search field positioned inside the hierarchy view.  

### File List
The Hierarchies are build from the following classes:
* GUI
  * Top Component for Hierarchies. See [Feature List](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#feature-list)   for more details  
[HierarchyView.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java)
  * A extension of HierarchyView that overwrites the construction function for creating Hierarchy elements   
[EditableHierarchyView.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/EditableHierarchyView.java)  
  * Default Hierarchy Element with pop up description  
[HierarchyEntryLayout.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayout.java)  
  * An extended Hierarchy Element with delete and edit functionality  
[EditableHierarchyEntryLayout.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/EditableHierarchyEntryLayout.java)  

  * Factory Class for construction of three HierarchyEntryLayout types  
[HierarchyEntryLayoutFactory.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayoutFactory.java)
* Domain
  * Manager for Hierarchies. Contains a list of root nodes. Used through Concept and Relation managers  
[HierarchyManager.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyManager.java)
  * Basic component for the Hierarchy.  
[HierarchyNode.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyNode.java)

See section [Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#design) for more Details


# Use of Vaadin Components and Features
Within the GUI we use a [TreeGrid](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html) for most of the features the Hierarchy offers. The TreeGrid allows the display of hierarchical multi column grids with expandable and collapsible elements.
Enabling of automatic construction of [HierarchyEntryLayouts](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayout.java) is done trough [TreeGrid.addComponentHierarchyColumn](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html#addComponentHierarchyColumn-com.vaadin.flow.function.ValueProvider-) where the function   
```java  
public HierarchyEntryLayout createNewHierarchyEntry(HierarchyNode node) {
    HierarchyEntryLayout<T> newLayout = new HierarchyEntryLayout<T>(node);
    return newLayout;
}
```
is used as the factory function for the TreeGrid. In the editable version of the Hierarchy the following function in EditableHierachyView.java overrides the former.
```java
@Override
public HierarchyEntryLayout createNewHierarchyEntry(HierarchyNode node) {
    HierarchyEntryLayout<T> newLayout;
    if (node.hasEntry() && node.getEntry().isEditable()) {
        newLayout = new EditableHierarchyEntryLayout<T>(node);
        newLayout.addListener(EditorRequestedEvent.class, this::fireEvent);
        newLayout.addListener(DeleteHierarchyObjectRequestedEvent.class, this::fireEvent);
    } else {
        newLayout = new HierarchyEntryLayout<T>(node);
    }     
    return newLayout;
}
```
# Design
## Gui Component Design
The [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) is build out of 3 members:  the [TreeGrid](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html), a list of roots and a member for registering a dragged object.
[HierarchyViews](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) extend [RulesOrMappingEditorView](https://github.com/Mari-Wie/ArchCNL/wiki/RulesOrMappingEditorView) to have a common "New <Concept|Relation> button. The View is Templated to allow Concepts and Relations to use the same mechanics.
The OutputView uses a plain [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) where the Input needs additional features for adding and editing Concepts and Relations.
This is realized through the Class [EditableHierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/EditableHierarchyView.java) which extends the [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) by overriding the function seen in Section [Use of Vaadin Components and Features](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies#use-of-vaadin-components-and-features). Control of how to build either plain or editable [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) is used in the layout which shows both types of Views [ConceptAndRelationView](https://github.com/Mari-Wie/ArchCNL/wiki/ConceptAndRelationView).


## Hierarchy Domain Design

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
* Collapsed and Expanded status of elements is [saved](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/_edit#use-of-vaadin-components) and reinstated on refresh
## Planned Features
* Save and load of hierarchies into the project files
* Undo-Redo for deletions and moves
    * Removal of restriction for separation nodes that enables deletion only for nodes with 0 children
* Automatic handling of child nodes on deletion of parent node
    * Child nodes are added to first available node one level above the deleted node
* Editing of separator node names

### Emitted Events
    NodeAddRequestedEvent
    DeleteHierarchyObjectRequestedEvent
    GridUpdateRequestedEvent
    EditorRequestedEvent