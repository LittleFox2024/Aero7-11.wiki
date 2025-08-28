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
* PopupItem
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