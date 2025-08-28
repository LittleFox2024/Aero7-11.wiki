# Button Class Overview



This class includes everything needed for various buttons including push buttons, checkboxes, radio boxes, and others. Note that while squares and circles are the default when mentioned, any shape works as long as they fit in the same box that the original fit in. The background must be transparent in all cases, and all sections have the `TRANSPARENCY` property set to `TRUE`. Another note is that all disabled items have a property included by default called `TEXTCOLOR`, which in Windows 11 24H2 is set to `109, 109, 109`.



Parts included here:

* Pushbutton
* Radiobutton
* Checkbox
* Commandlink
* CommandLinkGlyph



Parts not covered here:

* Groupbox
* Userbutton
* Radiobutton\_Lite
* Checkbox\_Lite
* Groupbox\_Lite
* PushButtonDropdown



## Parts



### Pushbutton:



This is what most people call a "button". It is a single option that can be clicked on to perform an action. For example, "OK" or "Cancel" buttons. This includes one image with six different boxes on a transparent background. The order of the boxes is this:



1. Normal - button style on its own if not hovered over or pressed.
2. Hot - button style when the mouse hovers over it.
3. Pressed - button style when the user is clicking it.
4. Disabled - button style when the button is not available (greyed out).
5. Default - style for the default button (usually normal with a blue highlight around it).
6. Default Animating - basically the same as default.



### Radiobutton



This is when there are two or more options, usually with circular buttons, where the user can choose only one of the options. This includes up to seven image files that look the same, but are each bigger than the last for differently scaled screens. All seven versions have the same layout. There are 8 circles on a transparent background in this order:



1. Unchecked Normal - this is the basic version, if not checked and not hovered over.
2. Unchecked Hot - button is unchecked and the mouse hovers over it.
3. Unchecked Pressed - button is unchecked and the user is in the process of clicking on it.
4. Unchecked Disable - button is unchecked and greyed out.
5. Checked Normal - default if the button is checked, and is not hovered over or clicked.
6. Checked Hot - button is checked and mouse hovers over it.
7. Checked Pressed - button is checked and the user is in the process of clicking it.
8. Checked Disabled - button is checked and greyed out.



### Checkbox



This type of button is usually a square, and allow a user to choose two or more options at the same time. They usually have some sort of check mark for selected options. There are seven images, all in the same layout at different sizing. Each image contains twenty pieces, in five groups of four. Each group follows this style: Normal, Hot, Pressed, Disabled. The five groups refer to:

1. Unchecked
2. Checked
3. Mixed - this is when a user partially selects an option. Usually has a line instead of a checkmark.
4. Implicit - automatically checked.
5. Excluded - this is checked but excluded. Usually has an X instead of a checkmark.



### CommandLink



This is a type of button introduced mostly used with wizards from Windows Vista and 7. This would usually show two to four options with a green arrow in front of each one. The user can click on it and it will act like a button. These are usually bigger than a normal button and centered. The arrow is now blue in newer versions (the arrow itself is under CommandLinkGlyph). This contains one image in the layout Normal - Hot - Pressed - Disabled - Default - Default\_Animating. All of them are partially transparent, and have `TEXTCOLOR` properties. Note that the third and the last may be completely transparent, appearing to be "missing" but that is the default behavior.



### CommandLinkGlyph



This is the arrow shown in a CommandLink. There are seven images, each in the style Normal - Hot - Pressed - Disabled - Default.





*For more information on buttons not covered here, see the advanced section, or you can look in the list of classes.*

