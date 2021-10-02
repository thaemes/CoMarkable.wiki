Welcome to the CoMarkable wiki!

# Update 2 October
* Drop hover events, they are being sent (h)over but they might be useless
* Test with an external wacom tablet to see what happens with the interface (1. connect tablet via OTG 2. check that /dev/input/event3 exists 3. test what happens with the UI, if it works or not 4. profit)
* If the wacom tablet works, find a way to get uinput running on the remarkable. If it doesn't... :(


# Update 23 June: Pen hover detection ideas
* Buffer incoming events.
* While emptying buffer we do not send events out.
* When a hover event is detected we stop writing out the buffer and 'open the floor' for local input to be sent out.
* All of this requires one NON-blocking program running.


# Update 16th June: Avoiding infinite-loop events
Linux re-edits the time stamp after you write events to the wacom buffer... This means `evtime` is not useful as an identifier of local vs. remote strokes.

Seemingly any wacom events from the struct are not useful for identification. 

Other options:
* Add another device [python-evdev](https://python-evdev.readthedocs.io/en/latest/tutorial.html#create-uinput-device-with-capabilities-of-another-device)
* Write remarkable strokes to the current file instead of to the wacom buffer. [drawj2d](https://sourceforge.net/p/drawj2d/wiki/reMarkable/)