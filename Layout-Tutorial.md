### Layout Intro ###

Here we dive headfirst into understanding layouts and how they affect our widgets. Every WidgetHandler [[WidgetHandler Tutorial]] has a root layout. We can add widgets directly to the WidgetHandler or the Layout we are using. WidgetHandlers default with a DumbLayout that merely holds positions of widgets. You have to set everything yourself, that's why it's called a DumbLayout.

Our LayoutBase class is defined in [Eagle/Gui/Layout/Layout.hpp](https://github.com/EdgarReynaldo/EagleGUI/blob/master/include/Eagle/Gui/Layout/Layout.hpp) See the header for full details of what LayoutBase can do and what that means for the derived layout classes.

We covered some of the methods of the Layout class in the [[WidgetHandler Tutorial]], specifically AddWidget, which adds the widget to the first unused slot in the layout or expands it by one if there are no unused slots. Here we discuss PlaceWidget, which also takes a parameter for the slot to place the widget in. To make slots available, call Resize with the maximum number of widgets to hold onto. You can also call RemoveWidget to remove a widget by its address, or ClearWidgets to remove them all. You may insert a widget into the layout as well using InsertWidget. InsertWidget takes a parameter for the slot to insert AFTER. EraseWidgetSlot will empty a widget by address or slot and rearranges the widgets in the layout by moving them left one slot. Be aware this resizes your layout by -1. You can use EraseWidgetSlot, and InsertWidget to dynamically resize your layout. Some times the order of the layout matters to the layout. Read more about the specific layouts in their headers. #include "Eagle.hpp" will include "Gui/Layouts.hpp" which includes all the layouts available in Eagle.

To safely request a widget area from a layout use RequestWidgetArea. It will give you back the Rectangle it would place that widget in if it was added to the layout.

Here is "Eagle/Layouts.hpp" : 
```
#include "Eagle/Gui/Layout/Layout.hpp"

#include "Eagle/Gui/Layout/DumbLayout.hpp"
#include "Eagle/Gui/Layout/PinLayout.hpp"
#include "Eagle/Gui/Layout/NPLayout.hpp"
#include "Eagle/Gui/Layout/FlowLayout.hpp"
#include "Eagle/Gui/Layout/GridLayout.hpp"
#include "Eagle/Gui/Layout/ClassicMenuLayout.hpp"
#include "Eagle/Gui/Layout/RelativeLayout.hpp"
#include "Eagle/Gui/Layout/DropDownList.hpp"
#include "Eagle/Gui/Layout/ListBox.hpp"
#include "Eagle/Gui/Layout/SplitterLayouts.hpp"
#include "Eagle/Gui/Layout/BasicTextButtonLayout.hpp"
#include "Eagle/Gui/Layout/ScrollView.hpp"
#include "Eagle/Gui/Layout/ScrollArea.hpp"
#include "Eagle/Gui/Layout/SimpleTable.hpp"
#include "Eagle/Gui/Layout/StickyLayout.hpp"

```
All layouts derive from Layoutbase and support adding, resizing, and removing widgets. Not all layouts support repositioning or resizing of widgets though, it depends on how they handler their widgets.

DumbLayout is just that. It neither positions nor sizes the widgets you add to it. You must position and size your widgets yourself.

PinLayout supports placing widgets on Pins, or pinned areas a widget would be if the layout was resized. It allows for both absolute and relative positioning. 

NPLayout is a nine patch layout for nine patch buttons where there are nine images used for each cell of a button widget. 

FlowLayout is based on the CSS3 FlexBox and supports anchor corners, horizontal and vertical alignment of widgets and flexible sizes and arrangements dependent on a widget's PreferredSize.

GridLayout supports a strict grid positioning and sizing mechanism that forms the widgets to the grid cells.

ClassicMenuLayout is a GridLayout with extra frills and lets you create menus. 

RelativeLayout is probably my favorite layout and allows you to place relative locations for your widgets.

DropDownList is just that, a listbox with scrolling capability that is shown when a listbox is activated.

ListBox uses a GridLayout with scrollers.

TwoWaySplitter is a multi pane widget that holds two widgets and controls a sizing bar placed between them either horizontally or vertically.

ScrollView allows you to show a view of a widget including images and other layouts.

ScrollArea is a ScrollView with horizontal and vertical scroll bars.

SimpleTable allows column and row based resizing of widgets in a simple table format.

StickyLayout allows you to use the StickyPosition class objects to 'stick' your widget onto another widget.

### Creating Layouts ###

Creating new layouts and widgets is fairly simple and straight forward. Inherit publicly from LayoutBase, WidgetBase, or the selected widget or layout class you wish to override in your new widget / layout. Remember if you inherit from LayoutBase or one of the layouts, you are already inheriting from WidgetBase, as every layout is also a widget. See the [[Widget Tutorial]] for the options available in the WidgetBase class to override or simply use as is. Here we cover the specifics of extending from the LayoutBase class. See [https://github.com/EdgarReynaldo/EagleGUI/blob/master/include/Eagle/Gui/Layout/Layout.hpp](Layout.hpp) for the Layout.hpp header file.

There are a few functions you may be interested in overriding.
```
   /// Override and call if you need special storage
   virtual void ReserveSlots(int nslots);
```
If you override ReserveSlots, make sure to call the ```LayoutBase::ReserveSlots``` in your overridden function. This allows you to reserve storage for anything your layout needs. ReserveSlots will be called when Resize is called so you don't need to do anything else to use this override.

These two virtual functions allow you to override the behavior when a widget needs to be repositioned.

```
   /// Called automatically on reposition
   virtual void RepositionAllChildren();
   virtual void RepositionChild(int slot);
```
Define these two overrides and use them to reposition all or one of your widgets.

```
   ///< Virtual function for layouts to override as necessary, returns the area the layout would use for the widget
   /*! Pass INT_MAX for a parameter if you don't care about the position or size
    *  NOTE : These functions do NOT change the widget's area, they only return the area that the layout would give it
    */
   virtual Rectangle RequestWidgetArea(int widget_slot , int newx , int newy , int newwidth , int newheight);
```
This function is important. You can call it to request an area for a widget without changing its actual size and position. However, when you override this function the layout responds by setting each widget's size and position to that given by RequestWidgetArea. This function calculates the size and position of every widget passed to it given a particular slot in the layout.

For instance here is ```GridLayout::RequestWidgetArea```'s implementation as an example of how to properly override this function.
```
Rectangle GridLayout::RequestWidgetArea(int widget_slot , int newx , int newy , int newwidth , int newheight) {
   const WidgetBase* widget = GetWidget(widget_slot);
   if (!widget) {
      return BADRECTANGLE;
   }
   Rectangle cell_rect = RequestWidgetRectangle(widget_slot);
   newx = cell_rect.X();
   newy = cell_rect.Y();
   newwidth = cell_rect.W();
   newheight = cell_rect.H();
   AdjustWidgetArea(widget , &newx , &newy , &newwidth , &newheight);
   return Rectangle(newx , newy , newwidth , newheight);
}
```

This GridLayout function uses two helper functions, one (RequestWidgetRectangle) to get the proper rectangle and two (AdjustWidgetArea) to clip it to the inner area of the layout. Most layouts will be more or less about as complicated as this and many have already been done for you. Don't forget the key to a proper widget hierarchy, a layout is a widget and so is a widget handler. They can be added to another layout to nest layouts. Happy layout making!








