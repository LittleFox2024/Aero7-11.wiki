# Menu Class Overview


This class includes the parts for menus, both in menu bars and right click.

**Note**: This has changed since Windows 11 21H2. Parts here will *NOT* apply in earlier versions.


Parts included here:

* BarBackground
* BarItem
* PopupBackground
* PopupBorders
* PopupCheck
* PopupGutter
* PopupSeparator
* PopupSubmenu
* Part 27 (Menu Item)


Parts not covered here:
* MenuItem (Not the same as Part 27)
* MenuDropDown
* MenuBarItem
* MenuBarDropdown
* Chevron
* Separator
* PopupItem
* SystemClose
* SystemMaximize
* SystemMinimize
* SystemRestore
* Part 21
* Part 22
* Part 23
* Part 24
* Part 25
* Part 26


## Parts


### BarBackground


This is the default menu bar background. Pretty simple this time. It contains a single image of two part: active then inactive.


### BarItem


This is what the name of a menu on a menu bar looks like. For example, the "File" or "Help" in many apps along the top. It is a single image with 6 states: Normal - Hot - Pushed - Disabled - DisabledHot - DisabledPushed. By default, only Hot and Pushed have their part of the image colored at all. The other versions are usually all completely transparent.


### PopupBackground


This is what popup menu backgrounds will be. It appears to be a single pixel in default Windows 11 with the color.


### PopupBorders


These are the borders around popup menus. Again, only a few pixels with the color.


### PopupCheck


This is the check or dot that will appear in some menus next to toggleable items. This has up to seven images, each containing four parts - Normal Check, Disabled Check, Normal Bullet, and Disabled Bullet.


### PopupGutter


This is left side of the menus. This is what allowed a separator along the side of menus in Windows Vista through 8 to exist. Consists of a single image, usually very small.


### PopupSeparator


This is the separator between sections of a menu. This is a single image, usually pretty small.


### PopupSubmenu


This is the small arrow that appears after menu items that can create a submenu. It consists of up to seven images, each with two parts (enabled and disabled).


### Part 27 (Menu Item)


This is the background of an option on a menu. When the user hovers or clicks on an item in the menu, this allows it to change. For some reason, it is Part 27 since Windows 11 22H2. It has one image, composed of four states - Normal, Active/Hover, Disabled, and Disabled/Active/Hover. I don't know for sure, but I think in Windows 10 and earlier MenuItem was used instead.



*For more information on menus not covered here, see the advanced section, or you can look in the list of classes.*