### Layout Intro ###

Here we dive headfirst into understanding layouts and how they affect our widgets. Every [[WidgetHandler Tutorial]] has a root layout. We can add widgets directly to the WidgetHandler or the Layout we are using. WidgetHandlers default with a DumbLayout that merely holds positions of widgets. You have to set everything yourself, that's why it's called a DumbLayout.

Our LayoutBase class is defined in [Eagle/Gui/Layout/Layout.hpp](https://github.com/EdgarReynaldo/EagleGUI/blob/master/include/Eagle/Gui/Layout/Layout.hpp) See the header for full details of what LayoutBase can do and what that means for the derived layout classes.

We covered some of the methods of the Layout class in the [[WidgetHandler Tutorial]], specifically AddWidget, which adds the widget to the first unused slot in the layout or expands it by one if there are no unused slots. Here we discuss PlaceWidget, which also takes a parameter for the slot to place the widget in. To make slots available, call Resize with the maximum number of widgets to hold onto. You can also call RemoveWidget to remove a widget by its address, or ClearWidgets to remove them all. You may insert a widget into the layout as well using InsertWidget. InsertWidget takes a parameter for the slot to insert AFTER. EmptyWidgetSlot will empty a widget by address or slot and rearranges the widgets in the layout by moving them left one slot. Be aware this resizes your layout by -1. You can use EmptyWidgetSlot, and InsertWidget to dynamically resize your layout. Some times the order of the layout matters to the layout. Read more about the specific layouts in their headers. #include "Eagle.hpp" will include "Gui/Layouts.hpp" which includes all the layouts available in Eagle.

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

### Creating Layouts ###



