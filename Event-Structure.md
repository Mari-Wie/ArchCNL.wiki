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
the resulting event chain could be realized with emitting a event from A and re-fireing it until it reaches B where a new event is created that contains the references to A and B. This new event would then be re-fired until it reaches the main presenter (the only place where domain access should happen) where it could be properly processed. Any element that needs to be updated after the transaction the update function can be called in the main presented from the references inside the event.