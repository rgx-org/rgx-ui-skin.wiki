codex translated from 스킨제작매뉴얼.txt

[ R A G N A R O K  o n l i n e : skin making manual ]

Because Ragnarok's GUI (Graphic User Interface) was made by applying a skin system,
the user can directly create or modify it if a few methods are properly understood.
For skins made this way, everything except the login interface is changed to that skin
and appears in the game.

0. Additional update items - as of May 31, 2002
   With the addition of the guild interface, the btn_edit button for changing the
   guild logo, the btn_send button for sending a message to all guild members, and
   the btn_view button for viewing the card image were added.

1. Getting Started
   First, download the ragnarok_basic.zip file that contains the Ragnarok basic skin.
   Extract that archive and save it in the directory where you will do the work.
   A skin is made by modifying the 74 files in the root of that folder and the
   124 files in the subfolder named basic_interface.
   So that you can check your work while working, it is recommended to create a
   folder named skin inside the folder where Ragnarok is installed
   (example: c:\program files\gravity\ragnarok\skin), create a folder with the
   name of the skin inside it, and extract the files there.
   Prepare a graphics program capable of pixel-level editing, such as Photoshop or
   Paint Shop.

2. Working
   The first point to be careful about is that, in the game, the color of the parts
   that must be displayed transparently is R255, G0, B255.
   If the color differs even slightly, it may not be displayed transparently, so do
   not forget that the transparent color is RGB(255, 0, 255)!
   Files must always be saved as BMP, and if you convert them to 256 colors through
   Photoshop's image > mode > index color menu, you can save space.
   Also!! Text, buttons, graphs, etc. appear only in fixed positions, so you must
   design carefully.
   (Parts marked with * collectively represent many file names.)

 [ Editing the 74 files in the root directory ]

   shop, chat_open, chat_close.bmp : icons shown externally when a user has
   created a chat room
   btn_*.bmp series : images for the basic buttons shown in the game
                      if '_a' is attached to the file name, it is the image that
                      appears when the cursor is over it
                      if '_b' is attached to the file name, it is the image that
                      appears when the cursor is pressed on it
                      if '_dis' is attached to the file name, it is the image used
                      when that button cannot be used
   btn_resize.bmp : resize button shown at the lower-right corner of windows that
   can be resized
   checkbox_*.bmp : images for checkboxes used in options or Tips of the Day
                    '_0' means a disabled checkbox
                    '_1' means an enabled checkbox
   colorchip.bmp : parts drawn directly by the program inside the game; the order
                   is as follows
                   the color chip is 32*32 in size, and is made up of 4*4 chips.
                   These chips are ordered from the upper left, going right one row
                   at a time, as 1,2,3,4 / 5,6,7,8
                   the color chip must absolutely be converted with index color and
                   saved as 256 colors!!

                   In each parenthesis, the numbers are in (Red, Green, Blue) order
                   A. Fill color for empty parts of windows after filling with the bitmap
                      1. Default color (255,255,255)

                   B. Selection box color when selecting a skill in the skill window
                      2. Usable skill (112,159,237) : general selection box
                      3. Disabled skill (180,180,180)
                      4. Passive skill (237,112,237)

                   C. Loading bar graph
                      5. Graph background color (242,242,242)
                      6. Graph color (42,75,143)

                   D. Experience / job experience graph in the Basic Info window
                      7. Graph border color (175,175,175)
                      8. Graph background color (255,255,255)
                      9. Graph color (86,127,207)

                   E. Combo box, menu
                      10. Border color (210,210,210)

                   F. When it is locked after pressing the exchange confirm button
                      11. Gray box (200,200,200)

                   G. Window for deciding the party experience distribution method
                      12. Border color (194,194,194)

                   H. Chat room
                      12. Unused slot
                      13. Border color (212,212,212)

   esc_*.bmp series : game-exit-related menu shown when pressing the Esc key
                      names ending with a are the default image
                      names ending with b are the image that appears when the
                      cursor is over it
                      names ending with c are the image that appears when the
                      cursor is pressed on it

   radiobtn_off, radiobtn_on.bmp : radio button

   scroll0bar_*.bmp : component series for the "bar" part of the long vertical
                        scroll bar
                      respectively: upper, middle (repeated when drawn), lower
   scroll0*.bmp : component series for the background and up/down button parts of
                    the long vertical scroll bar
                  respectively: up button, middle (repeated when drawn), down button

   scroll1bar_*.bmp : component series for the "bar" part of the long horizontal
                        scroll bar
                      respectively: left, middle (repeated when drawn), right
   scroll1*.bmp : component series for the background and left/right button parts
                    of the long horizontal scroll bar
                  respectively: left button, middle (repeated when drawn), right button

   sysbox_*.bmp : component series for system dialog boxes such as chat balloons or
                    NPC dialogue
                  '_bg' : background color repeated when drawn
                  '_ld' : lower-left end cap
                  '_lm' : left vertical repeated output
                  '_lu' : upper-left end cap
                  '_md' : middle lower repeated output
                  '_mu' : middle upper repeated output
                  '_rd' : lower-right end cap
                  '_rm' : right vertical repeated output
                  '_ru' : upper-right end cap

   sysbox_comparison_*.bmp : component series for the item comparison window
                             the composition is the same as sysbox_*.bmp

   btn_comparison_resize.bmp : item comparison window size-adjust button

   win_msgbox.bmp : message window shown when a message is displayed

 [ Editing the 124 files in the basic_interface directory ]

   arw_*.bmp : directional control buttons shown in the status window and various
   menus

   basewin_bg.bmp : background image of the Basic Info window

   basewin_mini.bmp : image of the Basic Info window when reduced

   btn_cartoff.bmp : merchant cart remove button

   btn_*_*.bmp series : basic function buttons shown in the Basic Info window
                        '_on' is the image for when the cursor is over it and when
                        it is pressed
                        '_off' is the basic image, in the inactive state
                        '_dis' is when it cannot be used (seems unused)

   btnbar_left, btnbar_mid, btnbar_right.bmp : lower finishing parts of chat
   windows, item windows, friend windows, etc.

   btnbar_left2, btnbar_mid2, btnbar_right2.bmp : lower finishing parts with
   buttons, for list windows, skill windows, etc.

   chatwin0_bg.bmp : background for the Create Chat Room window

   chatwin1_*.bmp series : left/right finishing parts and repeated parts of each
   resizable window (seems unused)

   collection_bg.bmp : background window for item description view mode. The image
   is drawn at the left position at a size of 75*100
                        corners use sysbox_*.bmp

   collection_comparison_bg.bmp : background of the item comparison window.
                                    corners use sysbox_comparison_*.bmp
                                    the background color of the item detail content
                                    is the 8th color of the 2nd row of colorchip.bmp

   cutline_0.bmp : does not need to be modified

   dialog_bg.bmp : image of the conversation input window at the bottom

   dialog_btn*.bmp : button for viewing the whisper target (history) list, 0 is
                       normal, 1 is when the cursor is over it, 2 is when it is
                       pressed

   dialog_mid, dialog_resize.bmp : does not need to be modified

   equipwin_bg.bmp : background image of the equipment window

   exchange_bg.bmp : background image of the exchange window

   grp_*.bmp : icons that show the state of group (party) members in the friend
   window

   GZE_BG.bmp : background of the player HP and SP gauges in the Basic Info window

   gzeblue_*.bmp : blue gauge in the normal state; left / right are the end
   caps respectively, mid is repeated in the middle

   gzered_*.bmp : red gauge in the dangerous state; left / right are the end
   caps respectively, mid is repeated in the middle

   ico_*.bmp series : status ailment icons

   item_invert.bmp : cursor that shows the equipable area by activating the part
   where the item will be equipped when an item is dragged in the equipment window

   itemwin_left, itemwin_right.bmp series : left and right end caps of the item
                                              slot window whose center part is
                                              repeatedly displayed in that window

   itemwin_mid.bmp : background area of one item slot where one item is placed
   (repeated when drawn)

   lv_up_*.bmp : level-up notification button shown at the lower left / right when
   leveling up

   mesbtn_*.bmp series : menu buttons of the friend window; '_a' is when the
                           cursor is over it, '_b' is when it is pressed
                         1 is send note, 2 is 1:1 chat, 3 is view information,
                         4 is find friend, 5 is expel

   mesbtn_left, mesbtn_mid, mesbtn_right.bmp : left end cap, middle repeat,
   and right end cap of the friend window menu

   optwin0_bg, optwin1_bg.bmp : option window backgrounds; 0 is system options,
   1 is personal information options (to be added later)

   shortitem_bg.bmp : background image of the shortcut item window

   shortitem_btn.bmp : slot edit button of the shortcut item window

   skill_up_*.bmp : level-up button shown in the skill window when a skill levels
                      up; '_a' is normal, '_b' is when the cursor is over it,
                      '_c' is when the cursor is pressed on it

   skillcollection.bmp : background image in skill description view mode

   statwin0_bg, statwin1_bg.bmp : background image of the status window; 0 is
   the numeric window, 1 is the tendency window

   sys_*_*.bmp : system buttons such as minimizing windows and closing windows;
   off is the normal state, on is the mouse-over state

   sysboxs_*.bmp : component series for the popup menu window shown on mouse
                     right-click
                   ld is the lower-left end cap
                   lu is the upper-left end cap
                   rd is the lower-right end cap
                   ru is the upper-right end cap

   tab_itm_*.bmp : tab buttons for each category in the item window; consumable,
   equipment, and other tabs respectively

   titlebar_fix.bmp : title bar of various windows whose window size does not change

   titlebar_left, titlebar_mid, titlebar_right.bmp : title bar of various
   windows whose size can be resized

   txtbox_btn_*.bmp : drop-down button that displays a list in chat windows, etc.

3. Saving
   Because the work must be checked continuously, it is best to create a skin
   folder in the folder where Ragnarok is installed, create a folder with the name
   of the skin you are making inside it, do the work there, and keep entering the
   game to check it continuously while working.

4. Notes
   The skin folder must be in the folder where Ragnarok is installed. In other
   words, it must be in the same location as bgm, screenshot, etc.
   A folder under the skin folder or a compressed file in WinZip format
   (alzip format may not be properly supported) is recognized as one skin.




Last modified : 2015/ 01/ 28
Gravity corp.
