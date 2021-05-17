Add these files to the [Official M5Stack Micropython](https://github.com/m5stack/M5Stack_MicroPython), and a home menu will appear. To add items to this home menu, just add them to the "Home" directory.

Each file should have mock-metadata:
`#--Name=The name of the program`
`#--Icon=four letter ID of the icon`
`#--Main=True or False, should it be shown in the menu`

Then you can write your code. Each file will be executed, and has access to all the things the menu does. Access the buttons with `buttonA.wasPressed(callback)`


## Buttons:
* buttonLeft
* buttonRight
* buttonUp
* buttonDown
* buttonO
* buttonX
* buttonStart
* buttonSelect
* buttonA
* buttonB
* buttonC