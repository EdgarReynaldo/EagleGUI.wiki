### Layout Intro ###

Here we dive headfirst into understanding layouts and how they affect our widgets. Every [[WidgetHandler Tutorial]] has a root layout. We can add widgets directly to the WidgetHandler or the Layout we are using. WidgetHandlers default with a DumbLayout that merely holds positions of widgets. You have to set everything yourself, that's why it's called a DumbLayout.

Our LayoutBase class is defined in [Eagle/Gui/Layout/Layout.hpp](https://github.com/EdgarReynaldo/EagleGUI/blob/master/include/Eagle/Gui/Layout/Layout.hpp) See the header for full details of what LayoutBase can do and what that means for the derived layout classes.

We covered some of the methods of the Layout class in the [[WidgetHandler Tutorial]], specifically AddWidget, which adds the widget to the first unused slot in the layout or expands it by one if there are no unused slots. Here we discuss PlaceWidget, which also takes a parameter for the slot to place the widget in. To make slots available, call Resize with the maximum number of widgets to hold onto. You can also call RemoveWidget to remove a widget by its address, or ClearWidgets to remove them all. You may insert a widget into the layout as well using InsertWidget. InsertWidget takes a parameter for the slot to insert AFTER. EmptyWidgetSlot will empty a widget by address or slot and rearranges the widgets in the layout by moving them left one slot. Be aware this resizes your layout by -1. You can use EmptyWidgetSlot, and InsertWidget to dynamically resize your layout. Some times the order of the layout matters to the layout. Read more about the specific layouts in their headers. #include "Eagle.hpp" will include "Gui/Layouts.hpp" which includes all the layouts available in Eagle.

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





