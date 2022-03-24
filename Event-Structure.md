Inside the WebGUI vaadin-events are used to propergate messages between the compmonents.
For every GUI-Element that needs to emit, receive or refire events the following method is required to be added to the class:\
   ` @Override`
    `public <T extends ComponentEvent<?>> Registration addListener(`
            `final Class<T> eventType, final ComponentEventListener<T> listener) {`
        `return getEventBus().addListener(eventType, listener);`
    `}`