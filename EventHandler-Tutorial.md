### EagleEventHandler tutorial ###
In this tutorial we will learn how to use the EagleEventListener, EagleEventSource, and EagleEventHandler classes. First we will cover the EagleEventSource as it is the basis for all EagleEvents. After that we will show how to listen for events using the EagleEventListener, and then finally we will cover the EagleEventHandler event queue and how to handle events in our gui. First we need to define our EagleEvent class, as it is the basis of event communication in Eagle.

#### EagleEvent ####
 

#### EagleEventSource ####
The EagleEventSource class is defined at line 561 of Events.hpp . 
 
https://github.com/EdgarReynaldo/EagleGUI/blob/0pt8pt6/include/Eagle/Events.hpp#L561

There is really only one function we're interested in, and that is EmitEvent : 
 
```   virtual void EmitEvent(EagleEvent e , EagleThread* thread = MAIN_THREAD);///< Emit an event from this source on the specified thread```
 
It takes two parameters, an EagleEvent e, and an EagleThread* thread. If you're not using multithreading, ignore the second parameter. The EagleEvent class was defined above. Simply fill in the fields for the event type you are interested in sending and call EmitEvent. 
 
To send an event we simply need to derive a new class from EagleEventSource and call the EmitEvent function when we want to send an event to our listeners.

#### EagleEventListener ####

#### EagleEventHandler ####