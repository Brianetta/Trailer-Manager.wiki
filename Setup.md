# Setting up your trailers

## The script and its controls

On your rover, place a prgrammable block, and copy the script into it using the Edit button. Make sure that the programmable block is enabled; it should display the version number in the output area on the right.

To use the script, you will need at least one screen, and one set of inputs. These can be any sort of screen that you prefer For example:

**Cockpit controls**

![Cockpit controls example](images/Cockpit_controls.png)

**Button controls**

![Button controls example](images/Button_controls.png)

To set a screen up, find its block in the K menu, and click Custom Data. Insert the following (placing it after the end if there is already other data there):

```ini
[trailer]
display=0
```

This tells trailer manager that you wish to display its menu on the first screen on this block. Many blocks have just one screen, like all the text panels and LCDs. Some have more than one, such as programmable blocks, cockpits and projector consoles. The screens are always numbered starting from 0, and the order is the same as the order that the screens appear in that block's menu. For example, in this cockpit, the screens are numbered as follows:

 0. Top Center Screen
 1. Top Left Screen
 2. Top RIght Screen
 3. Keyboard

![Cockpit screenshot](images/Cockpit_Screens.png)