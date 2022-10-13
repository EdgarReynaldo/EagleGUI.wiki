### EagleEventHandler tutorial ###
In this tutorial we will learn how to use the EagleEventListener, EagleEventSource, and EagleEventHandler classes. First we will cover the EagleEventSource as it is the basis for all EagleEvents. After that we will show how to listen for events using the EagleEventListener, and then finally we will cover the EagleEventHandler event queue and how to handle events in our gui. First we need to define our EagleEvent class, as it is the basis of event communication in Eagle.

#### EagleEvent ####

The `EAGLE_EVENT_TYPE` enum is defined on lines 51-144 of Events.hpp and defines the possible event types an EagleEvent may have. 1
 
https://github.com/EdgarReynaldo/EagleGUI/blob/0pt8pt6/include/Eagle/Events.hpp#L51-L144 
 
#### EagleEventSource ####
The EagleEventSource class is defined at line 561 of Events.hpp . 
 
https://github.com/EdgarReynaldo/EagleGUI/blob/0pt8pt6/include/Eagle/Events.hpp#L561

There is really only one function we're interested in, and that is EmitEvent : 
 
```   virtual void EmitEvent(EagleEvent e , EagleThread* thread = MAIN_THREAD);///< Emit an event from this source on the specified thread```
 
It takes two parameters, an EagleEvent e, and an EagleThread* thread. If you're not using multithreading, ignore the second parameter. The EagleEvent class was defined above. Simply fill in the fields for the event type you are interested in sending and call EmitEvent. 
 
To send an event we simply need to derive a new class from EagleEventSource and call the virtual EmitEvent function when we want to send an event to our listeners.

#### EagleEventListener ####
 
The EagleEventListener class is defined on lines 595-619 of Events.hpp and shows the functions available to a listener. The most important functions are RespondToEvent, ListenTo, and StopListeningTo.
 
https://github.com/EdgarReynaldo/EagleGUI/blob/0pt8pt6/include/Eagle/Events.hpp#L595-L619
 
Here are the function signatures for those functions : 
  
https://github.com/EdgarReynaldo/EagleGUI/blob/0pt8pt6/include/Eagle/Events.hpp#L613-L616

```
   virtual void RespondToEvent(EagleEvent e , EagleThread* thread = MAIN_THREAD)=0;

   virtual void ListenTo(EagleEventSource* s);///< Start listening to s
   virtual void StopListeningTo(EagleEventSource* s);///< Stop listening to s
```

The virtual RespondToEvent function takes an EagleEvent, and the EagleThread it is responding on. The default value for thread is MAIN_THREAD which is fine for non-multi-threaded programs. The function accepts an EagleEvent and responds to it according to the overridden function definition. You are meant to inherit from the EagleEventListener class to respond to an event.
 
An example is as thus : 
 
```
class Responder : public EagleEventListener {
public : 
   virtual void RespondToEvent(EagleEvent e , EagleThread* thread = MAIN_THREAD) {
      std::cout << "Event type " << EagleEventName(e.type) << " received." << std::endl;
   }
};
```
 
To listen to an EagleEventSource object, simply pass the address of the source object to the ListenTo function as follows : 
 
```
   Responder r;
   r.ListenTo(window);
```

To stop receiving events call StopListeningTo and pass it the address of the object you no longer wish to receive messages from. 
  
#### EagleEventHandler ####
 
