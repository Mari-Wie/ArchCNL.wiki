# Structure

New architecture rules are created in the RuleCreatorView and its subcomponents. The rules are made out of a subject component and a verb component, both of which can have optional conditional components. All subcomponents implement the RuleComponentInterface, which declares the getRuleString() method.

![4_ClassDiagram](https://user-images.githubusercontent.com/85446727/159741952-beb83cc5-5d94-4f66-864e-b85dfd4a6fec.png)

The SubjectComponent describes what the architecture rule is about. It is made out of a descriptor (Every, Only, No/Nothing, If, Fact:) and a concept it applies to. In most cases an additional optional condition can be attached to the concept.  

The VerbComponent has three possible implementations, depending on what descriptor was selected in the subject component.These differ greatly from one another and are thus described in three separate subcomponents. The VerbComponent is notified by events what the current SubjectComponent descriptor is and updates accordingly.

The grammar tree that covers all supported architecture rules thus is separated like this:
![5_GrammarTree_Colored](https://user-images.githubusercontent.com/85446727/159742148-cb090c48-4379-43c4-9638-ff2cc074665f.png)
* The blue section is covered by the SubjectComponent.class
* The yellow by the DefaultVerbComponent.class
* The green by the IfVerbComponent.class
* The brown by the FactVerbComponent.class

# DefaultVerbComponent

The DefaultVerbComponent has a total of six Vaadin components that are shown or hidden depending on the current selection state.

![6_DefaultStatementComponent-Colored](https://user-images.githubusercontent.com/85446727/159742361-b9fcd995-2ecb-4ff2-99c5-9b5a2b361054.png)

* one_firstCombobox = grey
* * The actual verb of the verb component
* two_firstVariable = yellow
* * A relation
* three_secondCombobox = pink
* * A modifier
* four_secondVariable = blue
* * A integer or a string
* five_thirdVariable = green
* * A concept
* six_addConditionCheckbox = orange
* * A checkbox that if checked adds a condition

To see which components should be shown the variable “currentState” should be called. CurrentState is an instance of the SelectionState enumeration where every state has a boolean array which corresponds to a component that should be shown. CurrentState is updated in the determineState method and the UI is updated in the updateUI method accordingly. 

# Limitations
## DefaultStatementComponent

The grammar tree supports statements like: “_Relation_ equal-to _Concept_” in the part that is implemented by the defaultStatementComponent. The current GUI only allows:
* “_Relation_ equal-to a _Concept_”
* “_Relation_ equal-to an _Concept_”

Equal-to a, equal-to an and equal-to “blank” are functionally equivalent. Meaning this is only a minor limitation. This was done to differentiate this selection branch to the: “_Relation_ equal-to _Variable_(Number/Char)”. The limitation is shown below with the red cross.

![Limitation](https://user-images.githubusercontent.com/85446727/159874789-61b9432a-8cb6-4725-9954-8fee25e33530.png)

## ConditionStatementComponent


The entire grammar tree for the ConditionStatementComponent is achievable with the currently available GUI options. But at some points you may have to enter the name of the wanted concept into the VariableTextfield manually instead of having the auto-complete, drag-and-drop combobox option. For Instance for the lowest branch shown in the picture: “_Relation_ equal-to a _Concept_ A(Letter modifier)”, you would have to type in “_Concept_ Letter” manually into the available textfield. 

![ConditionComponentSlim](https://user-images.githubusercontent.com/85446727/159877572-3a623d02-ea4b-4655-914e-4601dbf4dd35.png)
