# Hierarchies for Relations and Concepts
### Content
[Concepts and Relations](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#concepts-and-relations)    
[Hierarchy Overview](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#hierarchy_overview)  
[Use of Vaadin Components and Features](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#use-of-vaadin-components-and-features)  
[Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#design)  
[GUI Component Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#gui-component-design)  
[Hierarchy Domain Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#hierarchy-domain-design)  
[Feature List](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#feature-list)   

***

## Concepts and Relations
An architecture rule like _Every Aggregate must resideIn a DomainRing_ consists of rule-specific parts like _Every_, _must_ and _a_ but also of parts to model some properties of the analyzed source code (here _Aggregate_, _resideIn_ and _DomainRing_) that must either be mapped directly in the source code parser or by use of a manually created mapping.

However, the semantics of nouns like _Aggregate_ or _DomainRing_ greatly differ from that of the verbs like _resideIn_. Pointing out this difference is a key design choice for the model and the interface of the web-ui module. The nouns are referred to as Concepts while the verbs are called Relations.

Concepts and Relations can also differ by the ontology they are defined in. This is modelled in the inheritance structure below the abstract classes Concept and Relation in the model of the web-ui. A concept from the famix ontology is represented by an object of a different class than a conformance concept like ArchitectureViolation.
A special case in the inheritance structure are CustomConcept und CustomRelation. These classes require a manual mapping to the represented architectural elements.

All predefined concepts and relations and the ones defined by the user are managed in the ConceptManager respectively the RelationManager. Instances of these classes are manages directly by the MainPresenter of the web-ui. This prevents the creation of duplicates and can be used to supply both the mapping and rule editors on the input side as well as the query editor in the output side with filtered lists of the available concepts and relations for both sides. For example an ConformanceConcept like ArchitectureViolation has no place in mappings and thus must be filtered. 

If a new default concept or default relation must be added, the managers are the intended place to for this.

## Hierarchy Overview
<img align="right" src="https://user-images.githubusercontent.com/4548437/160854253-7ed2db2a-057b-4c9f-b0e7-a135006f27ba.png" width="420" height="350">
In the Gui we offer the use of hierarchies for sorting and grouping Concepts and Relations.  
The hierarchies are build to enable displaying Concepts and Relations and use Templates to provide a common design for
both types of hierarchies. The data is provided by the domain in form of a list of root nodes. The children contained in the  nodes provide the hierarchy. The list is used recursively to populate the View. Elements of the View can be dragged and dropped onto Vaadin elements where they are identified by their name. Drop targets have the task to discern if the dropped component is applicable to them. Updates are done through resetting the list of root nodes. On reset the view is then newly populated with the updated data. Extra steps have been implemented to keep expanded nodes expanded on refresh. The used Vaadin components do not provide this feature on their own. What they do provide is the option to reduce the content of the view to a selection of components. In the context of this the selection process is matching the node names to a search field positioned inside the hierarchy view.  

### File List
The Hierarchies are build from the following classes:
* GUI
  * Top Component for Hierarchies. See [Feature List](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#feature-list)   for more details  
[HierarchyView.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java)
  * A extension of HierarchyView that overwrites the construction function for creating Hierarchy elements   
[EditableHierarchyView.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/EditableHierarchyView.java)  
  * Default Hierarchy Element with pop up description and edit and delete functionality  
[HierarchyEntryLayout.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayout.java)  
  * Factory Class for construction of three HierarchyEntryLayout types  
[HierarchyEntryLayoutFactory.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayoutFactory.java)
* Domain
  * Manager for Hierarchies. Contains a list of root nodes. Used through Concept and Relation managers  
[HierarchyManager.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyManager.java)
  * Basic component for the Hierarchy.  
[HierarchyNode.java](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyNode.java)

See section [Design](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#design) for more Details


# Use of Vaadin Components and Features
Within the GUI we use a [TreeGrid](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html) for most of the features the Hierarchy offers. The TreeGrid allows the display of hierarchical multi column grids with expandable and collapsible elements.
Enabling of automatic construction of [HierarchyEntryLayouts](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyEntryLayout.java) is done trough [TreeGrid.addComponentHierarchyColumn](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html#addComponentHierarchyColumn-com.vaadin.flow.function.ValueProvider-) where the function   
```java  
    public HierarchyEntryLayout createNewHierarchyEntry(HierarchyNode node) {
        HierarchyEntryLayout<T> newLayout;
        HierarchyEntryLayoutFactory factory = new HierarchyEntryLayoutFactory<T>();
        if (node.isRemoveable()) {
            newLayout = factory.createRemovable(node);
            newLayout.addListener(DeleteHierarchyObjectRequestedEvent.class, this::fireEvent);
        } else {
            newLayout = factory.createStatic(node);
        }
        return newLayout;
```
is used as the factory function for the TreeGrid. In the editable version of the Hierarchy the following function in EditableHierachyView.java overrides the former.
```java
    @Override
    public HierarchyEntryLayout createNewHierarchyEntry(HierarchyNode node) {
        HierarchyEntryLayout<T> newLayout;
        HierarchyEntryLayoutFactory factory = new HierarchyEntryLayoutFactory<T>();
        if (node.hasEntry() && node.getEntry().isEditable()) {
            newLayout = factory.createEditable(node);
            newLayout.addListener(DeleteHierarchyObjectRequestedEvent.class, this::fireEvent);
            newLayout.addListener(EditorRequestedEvent.class, this::fireEvent);
        } else if (node.isRemoveable()) {
            newLayout = factory.createRemovable(node);
            newLayout.addListener(DeleteHierarchyObjectRequestedEvent.class, this::fireEvent);
        } else {
            newLayout = factory.createStatic(node);
        }
        return newLayout;
    }
```
# Design
## Gui Component Design
### HierarchyView
The [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) is build out of 3 members:  the [TreeGrid](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html), a list of roots and a member for registering a dragged object.
[HierarchyViews](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) extend [RulesOrMappingEditorView](https://github.com/Mari-Wie/ArchCNL/wiki/RulesOrMappingEditorView) to have a common "New <Concept|Relation> button. The View is Templated to allow Concepts and Relations to use the same mechanics.
The OutputView uses a plain [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) where the Input needs additional features for adding and editing Concepts and Relations.
This is realized through the Class [EditableHierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/EditableHierarchyView.java) which extends the [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) by overriding the function seen in Section [Use of Vaadin Components and Features](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies#use-of-vaadin-components-and-features). Control of how to build either plain or editable [HierarchyView](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/ui/common/conceptandrelationlistview/HierarchyView.java) is used in the layout which shows both types of Views [ConceptAndRelationView](https://github.com/Mari-Wie/ArchCNL/wiki/ConceptAndRelationView).

Emitted Events
* NodeAddRequestedEvent
* DeleteHierarchyObjectRequestedEvent
* GridUpdateRequestedEvent
* EditorRequestedEvent

### HierarchyEntryLayouts
These components are used to control the visuals and the edit functionality of the hierarchy entries.
They provide delte and edit events and the general look of the entry inside the [TreeGrid](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html) as well as the popup description. See [Use of Vaadin Components and Features](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#use-of-vaadin-components-and-features) for how they are constructed inside the grid.
Outside the construction of the [TreeGrid](https://vaadin.com/api/platform/14.8.6/com/vaadin/flow/component/treegrid/TreeGrid.html) these are only used in their own events and as such replacement of this layout, if necessary, should not be an issue. They are constructed through a [HierarchyEntryFactory](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies#hierarchyEntryFactory)

Emitted Events
* ConceptGridUpdateRequestedEvent
* RelationGridUpdateRequestedEvent
* ConceptHierarchySwapRequestedEvent

### HierarchyEntryFactory
The [HierarchyEntryFactory](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies#hierarchyEntryFactory) was added to have a single place where the three types of hierarchy entries are constructed.
Three types are required to handle the cases: 
* Separator Node: a node with no entry, only for organizational purpose. Allows deletion if number of Children is 0.
* Editable Node: a node that can be edited and deleted
* Static Node: a node that can not be deleted or added, used for default Relations/Concepts
A class hierarchy was seen as unnecessary as a Factory is a simpler and less complex method to solve the problem.

## Hierarchy Domain Design
The hierarchy Design in the domain is kept as simple as possible. [HierarchyNodes](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyNode.java) contain only a text which is the name of the Node, a list of children and an optional entry. The entry represents the domain object of either type Concept or Relation and is only set if the node represents such a type. Separator nodes do not have an entry.
In case of a node representing a Concept or Relation the text of the node is the name of given object. Otherwise the text is set through the constructor. [HierarchyNodes](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyNode.java) provide two constructors which represent the two use cases the of either being a separator or a representation of a domain object.  

[HierarchyNodes](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyNode.java) do not contain a reference to their parent. Adding this reference was seen as source of potential complexity and error source. The drawback of this decision is that for finding a parent node, which is necessary in some cases, the whole hierarchy has to be searched until a node is found which contains the node which parent is sought.  

Further the decision was made to not introduce special cases for root nodes inside the [HierarchyNodes](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyNode.java). The special cases needed for this are handled in the [HierarchyManager](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyManager.java) where a list of root nodes is maintained.
This was done to keep a simple structure with one java type of nodes and to not have to handle multiple classes.

Templatization of the Concept and Relations was made possible throgh [HierarchyObject](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/conceptsandrelations/HierarchyObject.java).

The [Concept](https://github.com/Mari-Wie/ArchCNL/wiki/Domain-Managers#conceptmanager) and [RelationManager](https://github.com/Mari-Wie/ArchCNL/wiki/Domain-Managers#relationmanager) each extend the [HierarchyManager](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyManager.java) which results in them having a regular [TreeMap](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/TreeMap.html)
of their own, containing a list of existing Concepts/Relations, in addition to the [HierarchyManagers](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyManager.java) list of roots and in turn hierarchy. This doubles the references needed to be stored but allows to treat the [HierarchyManager](https://github.com/Mari-Wie/ArchCNL/blob/5e80b8e95b1971689624219993043ca5b25dddf8/web-ui/src/main/java/org/archcnl/domain/common/HierarchyManager.java) as a sort of add on instead of a required feature. Slight modifications of the managers is required to remove the hierarchies if required. 

### Noted design flaw
Right now the nodes entry is a reference which can be null in case of a node being used as a separator. This is a flat and should be replaced by using a [Optional](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Optional.html)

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
* Collapsed and Expanded status of elements is [saved](https://github.com/Mari-Wie/ArchCNL/wiki/Hierarchies/#use-of-vaadin-components-and-features) and reinstated on refresh
## Planned Features
* Save and load of hierarchies into the project files
* Undo-Redo for deletions and moves
    * Removal of restriction for separation nodes that enables deletion only for nodes with 0 children
* Automatic handling of child nodes on deletion of parent node
    * Child nodes are added to first available node one level above the deleted node
* Editing of separator node names

