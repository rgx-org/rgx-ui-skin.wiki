The fastest way I've found to edit the button templates is:  
### Normal state
* Open template and configure layers for normal state: (New hover off, clicked text off, text on)
* Right click Text layer -> Edit text on canvas
* CTRL+A then type new button text
* Press ESC, then press Q to use "align tool"
* Click the center align button (vertical middle button)
* Press CTRL+Shift+E to export, change filename to correct number/variant (e.g. esc_01a.bmp), then press Enter (and press Enter again to replace)
* Make sure RGB format is set to 24 bit (R8 G8 B8)
  * Ensure compatibility option for color space is unchecked.
  * To make subsequent exports faster, after selecting 24bit click Save Settings
* Press ALT+E
### Hover state
* Continuing from above, turn on New Hover layer
* Press CRTL+Shift+E for export window, change "a" to "b" in the filename and press Enter (and press Enter again to replace)
  * Fastest way to do this is to press Right arrow once, then backspace, then b, then Enter, then Enter once again
* Press ALT+L (to load setting), wait 1/2-1 second to make sure the setting loads, then press ALT+E
### Clicked state
* Continuing from above, turn off Text layer, turn on Clicked text layer
* Right click Clicked text layer -> Edit text on canvas
* CTRL+A then type new button text
* Press ESC then press q to select align tool
* Click the center align button (vertical middle button)
* Press M to select the Move tool, then click on the Move tool to change input context (so arrow key works)
* Press right arrow key ONCE to correctly set offset
* Press CRTL+Shift+E for export window, change "b" to "c" in the filename and press Enter (and press Enter again to replace)
* Press ALT+L (to load setting), wait 1/2-1 second to make sure the setting loads, then press ALT+E

To modify subsequent files, perform the actions in reverse: currently editing clicked state so modify text to new text, export file changing number only, then turn off clicked text and turn on text, modify text, export changing b to c, and so on.  
Then you'll eventually reach back to the default state and can continue the process all over again and continue looping and reversing over and over until all done.
