```colorchip.bmp```
* Basic palette for some UI elements
* Documented here: [[colorchip.bmp]]

```esc_XXXx.bmp```
* Buttons in the ESC menu
  * ```a``` is standard variant
  * ```b``` is hover variant
  * ```c``` is pressed down variant
* ```001``` Game Settings
* ```01``` Character Select
* ```02``` Return to game
* ```05``` Resurrection <game specific>
* ```08``` Battlemode shortcut settings
* ```09``` Exit to Windows
* ```10``` Return to last save point


```scroll0bar_down.bmp```
* Vertical scroll bar
* Bottommost 4 pixels

```scroll0bar_mid.bmp```
* Vertical scroll bar
* Middle 4 pixels
* These are repeated for the length of the scroll bar
* The bottom most pixels will be truncated if it's too long

```scroll0bar_up.bmp```
* Vertical scroll bar
* Topmost 4 pixels

```scroll0down.bmp```
* Vertical scroll bar
* Bottom anchor, the down arrow scroll button

```scroll0mid.bmp```
* Vertical scroll bar
* Background of the scroll bar
* Pattern repeats itself for the length of the scroll bar
* Bottom most pixels will be truncated if it's too long

```scroll0up.bmp```
* Vertical scroll bar
* Top anchor, the up arrow scroll button

```scroll1bar_left.bmp```
* Horizontal scroll bar
* Left-most 4 pixels

```scroll1bar_mid.bmp```
* Horizontal scroll bar
* Middle 4 pixels
* These are repeated for the length of the scroll bar
* The bottom most pixels will be truncated if it's too long
* This is not used for the volume sliders in the settings window. Only the _left and _right are used.

```scroll1bar_right.bmp```
* Horizontal scroll bar
* Right-most 4 pixels

```scroll1left.bmp```
* Horizontal scroll bar
* Left anchor, the left arrow scroll button

```scroll1mid.bmp```
* Horizontal scroll bar
* Background of the scroll bar
* Pattern repeats itself for the length of the scroll bar
* CAUTION: weird things happen in the volume sliders - the rightmost 1/6th sometimes skips the rightmost column of pixels ??

```scroll1right.bmp```
* Horizontal scroll bar
* Right anchor, the right arrow scroll button

```shortcut_1_bts.bmp```
* Hotkey bar variant toggle, first variant selected

```shortcut_2_bts.bmp```
* Hotkey bar variant toggle, second variant selected



```basic_interface/arw_right.bmp```
* Status window button to raise stats
* _??may be used for other items??_

```basic_interface/basewin_bg2.bmp```
* Basic Information window
* Titlebar in the image has no effect (titlebar_*.bmp)
* Empty HP/SP bar area has no effect (gze_bg1.bmp)

```basic_interface/btnbar_(left|mid|right)X.bmp```
* Bottom border of the Inventory and Game Settings windows
  * No trailing number is for:
    * Inventory window
    * Party window
    * Chat window (although it's covered up by the input/text bar)
  * Trailing ```2``` is for 
    * Game Settings window
    * Join/Create guild dialog and the guild recruitment list, as well as the guild information window
* ```left``` is for the bottom left
* ```mid``` is the middle spread, it repeats for the width of the window
* ```right``` is for the bottom right hand corner
  * This is mostly obscured by the resize window handle
  * CAUTION: this is often clipped by the previous mid-tile. ©
  * This is not displayed on the Game Settings window or rather the first column of pixels is displayed only.


```basic_interface/gze_bg1.bmp```
* Background for HP/SP bars in the Basic Information window

```basic_interface/gzeblue_left.bmp```
* HP/SP progress bar for actual value in the Basic Information window
* Left-most 4 pixels

```basic_interface/gzeblue_mid.bmp```
* HP/SP progress bar for actual value in the Basic Information window
* Middle column of pixels which is stretched to fill

```basic_interface/gzeblue_right.bmp```
* HP/SP progress bar for actual value in the Basic Information window
* Right-most 4 pixels

```basic_interface/itemwin_(left|right).bmp```
* Background for the inventory window and shop windows: left-side and right-side
* Pattern repeats, however caution on the bottom right hand corner. Weird stuff happens there.

```basic_interface/itemwin_mid.bmp```
* Background for the actual item in the inventory window
* Item tiles for each item slot in the inventory window.

```basic_interface/new_item.bmp```
* Background for the "new" items in the inventory window
* Item tiles for each "new" item slot in the inventory window

```basic_interface/statwin_bg.bmp```
* Status window body

```basic_interface/sys_base_off.bmp```
* Top left button for most windows
* Doesn't appear to do anything
* CAUTION: **is actually the 2 buttons in the chat box**
* This is when the button is not clicked
* CAUTION: if there are pixels that are drawn in the ```_on``` variant that are not drawn (transparent magenta) in **this** variant, they will stay drawn when not hovered over anymore

```basic_interface/sys_base_on.bmp```
* Top left button for most windows
* Doesn't appear to do anything
* This is when the button is hovered over or clicked
* CAUTION: if there are pixels that are drawn in **this** variant that are not drawn (transparent magenta) in the ```_off``` variant, they will stay drawn when not hovered over anymore

```basic_interface/sys_close_off.bmp```
* Top right button for most windows
* Will close the window when clicked
* This is when the button is not clicked
* CAUTION: if there are pixels that are drawn in the ```_on``` variant that are not drawn (transparent magenta) in **this** variant, they will stay drawn when not hovered over anymore

```basic_interface/sys_close_on.bmp```
* Top right button for most windows
* Will close the window when clicked
* This is when the button is hovered over or clicked
* CAUTION: if there are pixels that are drawn in **this** variant that are not drawn (transparent magenta) in the ```_off``` variant, they will stay drawn when not hovered over anymore

```basic_interface/sys_mini_off.bmp```
* Top second from the right button for most windows
* Is only displayed if the window can be minimized
* Will collapse/minimize the window when clicked
* This is when the button is not clicked
* CAUTION: if there are pixels that are drawn in the ```_on``` variant that are not drawn (transparent magenta) in **this** variant, they will stay drawn when not hovered over anymore

```basic_interface/sys_mini_on.bmp```
* Top second from the right button for most windows
* Is only displayed if the window can be minimized
* Will collapse/minimize the window when clicked
* This is when the button is hovered over or clicked
* CAUTION: if there are pixels that are drawn in the ```_on``` variant that are not drawn (transparent magenta) in **this** variant, they will stay drawn when not hovered over anymore

```basic_interface/titlebar_fix.bmp```
* Titlebar background
* Status and Equip window only

```basic_interface/titlebar_left.bmp```
* Titlebar background
* Leftmost 12 pixels

```basic_interface/titlebar_mid.bmp```
* Titlebar background
* Middle portion

```basic_interface/titlebar_right.bmp```
* Titlebar background
* Rightmost 12 pixels