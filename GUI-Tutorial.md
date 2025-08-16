### Intro ###
In EAGLE, there is a fully functional graphics user interface system through which you can graphically get input from your user.

In Eagle, The WidgetBase class is responsible for all widget base class abilities. For the things that are common to all the widgets. Like a CSS Box layout, a set of colors to display in, a set of messages that they may pass through an EagleEventHandler or the WidgetHandler parent. A WidgetHandler takes care of all the necessary automatic workings of the widget system. They control the display and event handling of the GUI in Eagle. The third component is the LayoutBase base class, which controls placement and movement of widgets. Each WidgetHandler has a master layout that controls placement of widgets.


