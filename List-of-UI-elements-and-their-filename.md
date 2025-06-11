```btn_resize.bmp```
* Window resize handle shown in bottom right of resizable windows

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


```scroll(0|1)bar_(down|up|left|right|mid).bmp```
* These are for the vertical (```0```) and horizontal (```1```) scroll bars
* Non-```mid``` is the 4 edge-most pixels
* ```mid``` is the middle 4 pixels repeating. The bottom-most (for vertical) or right-most (for horizontal) pixels will be truncated if it doesn't align perfectly with scroll size including edge-most sprites.
  * This is not used for the volume sliders in the settings window. Only the ```_left``` and ```_right``` are used.

```scroll(0|1)(down|up|left|right|mid).bmp```
* Vertical (```0```) and horizontal (```1```) scroll "anchor" buttons (and scroll background ```mid```). The buttons used to scroll up, down, left, right when not clicking and dragging the bar itself.

```shortcut_(1|2)_bts.bmp```
* Hotkey bar variant toggle. Either first (```1```) or second (```2```) selected.

```basic_interface/arw_right.bmp```
* Status window button to raise stats
* _??may be used for other items??_

```basic_interface/basewin_bg2.bmp```
* Basic Information window
* Titlebar in the image has no effect (titlebar_*.bmp)
* Empty HP/SP bar area has no effect (gze_bg1.bmp)

```basic_interface/battle_option(2)_(a|b).bmp```
* ```_a``` suffix is used for new chat tab
* ```_b``` suffix is used for what is displayed in that chat tab
* ```2``` is used for hover, while no digit is used for base/non-hover state 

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

```basic_interface/chatmode_(off|on).bmp```
* Button used in the chat window to turn off/on the input box.

```basic_interface/chatwin.bmp```
* Background used for the create chatroom window, along with the text descriptions.
* This is an indexed color bitmap originally in game, however the game will load an 24bit RGB bitmap just fine instead.

```basic_interface/dialog_gb.bmp```
* Background for the chat input bar

```basic_interface/dialog_btn(0|1|2).bmp```
* Button used for bringing up the recent private message list in the chat bar.
* ```0``` for base state, ```1``` for hover, and ```2``` for pressed.

```basic_interface/dialog_mid.bmp```
* unsure.

```basic_interface/equipwin_bg2.bmp```
* Equip window

```basic_interface/gze_bg1.bmp```
* Background for HP/SP bars in the Basic Information window

```basic_interface/gzeblue_(left|mid|right).bmp```
* HP/SP progress bar for actual value in the Basic Information window
* Edge-most 4 pixels. ```mid``` is the middle single column of pixels which is stretched to fill.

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

```basic_interface/sys_(base|close|mini)_(off|on).bmp```
* Buttons in the title bar for most windows (top left and the two top right buttons)
* ```off``` is the base state, when not clicked or hovered.
* ```on``` is the hover over and pressed state.
* ```base``` the top left, doesn't appear to do anything
  * CAUTION: **is actually the 2 buttons in the chat box**
* ```close``` the top right-most, this will close the window when clicked
* ```mini``` the top second-right-most, this will minimize the window when clicked
* CAUTION: if there are pixels that are drawn in the ```on``` variant that are not drawn (transparent magenta) in **this** variant, they will stay drawn when not hovered over anymore

```basic_interface/titlebar_(fix|left|mid|right).bmp```
* Titlebar background
* ```fix``` is used for Status and Equip window only
* ```left``` and ```right``` are for the edge-most 12 pixels, where ```mid``` is for the middle portion, repeating.

```basic_interface/bt_itemdeal_lock_(on|off)(_over|_press)```
* Button used for locking/unlocking item trading. Has hover and pressed variants for both on and off states.

```basic_interface/bt_sort(_over|_press)```
* Button used for sorting inventory. Has hover (```_over```) and pressed (```_press```) states.

```basic_interface/itemwin_(mid|new)_lock```
* Background for items in the "fav" tab. ```mid``` is the default background, while ```new``` is used for new items.





