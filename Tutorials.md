## Tutorials ##

These tutorials are meant to be read in order, but advanced users may skip around as they please.

The first thing we need is to learn about the EagleSystem class. This is the base class for Eagle system drivers, and backend system drivers like Allegro 5 must inherit and override this class. That's where the magic comes from.

[[System Tutorial]]
 
The next most important class in Eagle is the EagleGraphicsContext base class. Backend drivers override this class to provide windowing and drawing capabilities for Eagle.

[[Graphics Context Tutorial]] 

Next comes the GUI tutorial. There are three main components to the GUI in Eagle. A widget, a layout, and a widget handler. Widgets are the meat and potatoes of the GUI in Eagle and handle all the nitty gritty details of handling input and turning it into graphics. 
 
[[Widget Tutorial]]
 
[[Layout Tutorial]]
 
[[WidgetHandler Tutorial]]
 
