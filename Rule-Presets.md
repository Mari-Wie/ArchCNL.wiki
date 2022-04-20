**Please note: This page is still work in progress.**

This section describes the most important technical details of creating architecture rules and options from presets. The process on how to use this feature is described [here](https://github.com/Mari-Wie/ArchCNL/wiki/Using-Rule-Presets). You should be familiar with the process in order to understand the following description of the more technical details. Within this wiki-page the steps from the process will be referred

As the UI of ArchCNL is build using the Model View Presenter Pattern, this is also used within the process of using presets. Therefore the implementation consists of three main components: 

* Model-Classes: All Model Classes that are used within the process of using presets are stored [here](https://github.com/Mari-Wie/ArchCNL/tree/master/web-ui/src/main/java/org/archcnl/domain/input/model/presets).
* [PresetsDialogView](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/presets/PresetsDialogView.java): Within the process, the view is a [dialog](https://vaadin.com/docs/v14/ds/components/dialog) using three [tabs](https://vaadin.com/docs/v14/ds/components/tabs). The view is firing events that are handled by the presenter.
* The [PresetsDialogPresenter](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/presets/PresetsDialogPresenter.java): This presenter is used for handling most of the events that are fired from the PresetsDialogView, which will be described throughout this page.

Within the process of importing architecture rules and mappings from presets, there are 4 events that are fired from the View and handled by presenters. These events will be described in the following.

# ArchitecturalStyleSelectedEvent

This event is fired whenever the user clicks on a specific architecture style in order to know about the currently selected style at all times.

It is fired from the [ArchitectureStyleSelection](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/ui/inputview/presets/ArchitectureStyleSelection.java) UI-Component. 

# RuleSelectionTabRequestedEvent

When the user clicks the "next" button after selecting the architectural style, this event is fired from [here](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/inputview/presets/PresetsDialogView.java#L64).

Once handled, this will open up a [ArchitectureRuleSelection](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/inputview/presets/ArchitectureRuleSelection.java) Component on a dedicated tab.

As it can be seen in the constructor of the ArchitectureRuleSelection this class takes an [ArchitecturalStyleConfig](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/domain/input/model/presets/ArchitecturalStyleConfig.java) as a [parameter to the constructor](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/inputview/presets/ArchitectureRuleSelection.java#L32-L35).

The ArchitecturalStyleConfig defines the following information:

1. the defined architecture rules for the architectural style.
2. the variable parts of the architecture style (the parts of the rules and mappings that need to be customized to check the conformance of a specific application).
3. which variable parts are used within which architecture rules.

These information are defined in a json-file and are then processed into java objects. This is done [here](https://github.com/Mari-Wie/ArchCNL/blob/master/web-ui/src/main/java/org/archcnl/domain/input/model/presets/ArchitecturalStyleConfigManager.java).

When the "architecture rules" tab is opened ArchCNL will read the defined rules from this configuration and display them in the UI.

# ArchitectureRulesSelectedEvent

This event is fired from [here](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/inputview/presets/PresetsDialogView.java#L70) after the user has selected the architecture rules that should be applied.

Based on the selected rules, only the relevant input-options (textfields, grids etc) will be rendered within the dialog. That way the user will not be confused with input options that are not relevant based on the architecture rules that have been selected.

# ValidateArchitecturalStyleFormEvent

This event is also fired from the PresetsDialogView after confirming the inputs that have been entered on the architecture information tab of the dialog. It will validate the inputs made by the user or raise a notification on the ui in case not all inputs have been entered. The method behind can be found [here](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/inputview/presets/ArchitecturalStyleForm.java#L170). 

In case the form is valid the Presenter will create the Rules, Concepts and Relations for the architectural style selected at the beginning. How this is done for the microservice architecture can be seen by following the method calls from [here](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/inputview/presets/PresetsDialogPresenter.java#L199)

# UpdateRulesConceptsAndRelationsRequestedEvent

The last event that is fired from the UI updated the main view of archcnl because this view holds the ui components for the rules, concepts and relations. Therefore the [MainPresenter](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/MainPresenter.java) will handle this event. The method handling the event can be found [here](https://github.com/Mari-Wie/ArchCNL/blob/097fd0e05f60b6ddc078c9bf7cbe2b9747d963a2/web-ui/src/main/java/org/archcnl/ui/MainPresenter.java#L216).

After this event has been handled, the custom concepts and relations will be visible in the ui. Also the rules that have been selected will be shown.
