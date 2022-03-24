# Events
Inside the WebGUI vaadin-events are used to propagate messages between the components.  
For every GUI-Element that needs to emit, receive or re-fire events the following method is required to be added to the class:
```Java
@Override
public <T extends ComponentEvent<?>> Registration addListener(
        final Class<T> eventType, final ComponentEventListener<T> listener) {
    return getEventBus().addListener(eventType, listener);
}
```
# Collecting all necessary items for transaction
Events are meant to be propagated from their source to a point where all required items could be collected.
If for example a element (A) in the lowest layer of GUI-Elements needs itself, a component (B) in the middle of the layers and access to the domain (C)
the resulting event chain could be realized with emitting a event from A and re-firing it until it reaches B where a new event is created that contains the references to A and B. This new event would then be re-fired until it reaches the main presenter (the only place where domain access should happen) where it could be properly processed. Any element that needs to be updated after the transaction the update function can be called in the main presented from the references inside the event.
## Updating separated components on the same layer
For components that are on the same layer but have no connection to each other, things get a bit more complicated.
Lets assume the following structure:  
![image](https://user-images.githubusercontent.com/4548437/159882001-b6e9d63e-80a2-4156-a9ba-9afbeb90c601.png)  
With this structure **Element1** emits a event where the domain is updated and **Element2** needs to be updated after the domain update.
There are three options of how to handle this:
1. Catch the event in View and add **Element2** and **Element1** to a new event.
This option is problematic since other elements could be added over time and as such the event would need to be adjusted accordingly.
2. Have every View and Element have an update function which can be called in the presenter and then recursively updates all sub-objects.
3. On a necessary update just rebuild the component from the point on where the same layer elements are situated.

**Option 3** is the preferred variant and will lead to less complex events, less maintenance costs for the code and requires the GUI-objects to have no relevant internal state that needs to be saved. In this context that means that GUI objects are only build from passed on domain information.  


# Creating new events example code
```Java
// extending ComponentEvent witht the source of the event
public class <Name>Requested extends ComponentEvent<MainView> {

    public enum RulesOption {
        IMPORT_FROM_FILE,
        IMPORT_RULE_PRESETS
    }

    private static final long serialVersionUID = 7994033413072875198L;
    private RulesOption option;

    // The constructor takes care of gathering everything that is required from the source
    public RulesOptionRequestedEvent(
            final MainView source, final boolean fromClient, final RulesOption option) {
        super(source, fromClient);
        this.option = option;
    }
    // some getters and setter
    public RulesOption getOption() {
        return option;
    }

    /** Handling events can be done inside the event to prevent code bloat 
    *   in the main- or other sub-presenter. Take care not to pass domain related
    *   objects, this would cause coupling with the domain which must be avoided.
    **/
    void handleEvent(String domainObjectName){
        source.updateSomeName(domainObjectName);
    }

}
```