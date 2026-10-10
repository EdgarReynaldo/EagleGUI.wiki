# Widget Tutorial

Here we learn first how to use widgets [Using Widgets](https://github.com/EdgarReynaldo/EagleGUI/wiki/Widget-Tutorial#using-widgets) and next how to [Create Widgets](https://github.com/EdgarReynaldo/EagleGUI/wiki/Widget-Tutorial/#create-widgets).

## Using Widgets
First we should look at the public methods in the ``WidgetBase`` class. These are the mainstay of functions available for ``WidgetBase`` derived objects, of which all widgets are derived from. There is a lot of functionality and a diverse set of functions for all your widget needs. First let's go over the main interface of a widget. From [WidgetBase.hpp](https://github.com/EdgarReynaldo/EagleGUI/blob/master/include/Eagle/Gui/WidgetBase.hpp#L232-L236) we have the following 3 functions : 

````
   int HandleEvent(EagleEvent ee);///< Handles the event passed to it, and returns a bitfield composed of 
                                  ///< flags specified by @ref DIALOG_RETURN_VALUE
   int Update(double dt);///< Updates the widget based on the delta time, and returns a bitfield composed of
                         ///< flags specified by @ref DIALOG_RETURN_VALUE
   void Display(EagleGraphicsContext* win , int xpos , int ypos);///< Displays the specified widget on the graphics window at x,y
````
These 3 functions are common to all widgets, and since a WidgetHandler and a LayoutBase inherit from WidgetBase, they have these functions as well. Generally you only call these functions on the top level WidgetHandler object and it will handle the details of passing the event, updating, and drawing all the widgets it holds.

HandleEvent is how the widget reacts to events in the system. Pass the event into the widget and it will change it's state accordingly. See the [[EventHandler Tutorial]] for details on events.

Update passes time in your widget so that it may be animated.

Display draws the widget at the specified position on the window. The widget's stored position will be added to the coordinates passed.



## Create Widgets

The 4 most common actions taken by a new widget call the protected version of functions above^. They are protected in WidgetBase, but you can overload them in derived class widgets. The 4 functions you will possibly want to override are : 

```
protected :
virtual int  PrivateHandleEvent();
virtual int  PrivateCheckInputs();
virtual int  PrivateUpdate();
virtual void PrivateDisplay();
```
These protected functions are called by the public interface given in WidgetBase above^. ```HandleEvent``` calls both PrivateHandleEvent and PrivateCheckInputs. There are two functions available to override as you will want to respond to events in the gui otherwise they will do nothing robustly until you do. PrivateUpdate is for you to update any objects in your widget based on the time passed in the gui. PrivateDisplay is where you tell your new widget how to draw itself.



