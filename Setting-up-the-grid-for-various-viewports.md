# Setting up the 12 column grid for various viewports

## So here's the story...

Paul recently had to design some screens for a prototype he was building. He wanted the prototype to run on his iPhone 6 so he added the iPhone 6 artboard to his document - Awesome! This gave Paul the correct viewport size for iPhone 6 (375dp) however it didn't show the GUI's 12 column responsive grid. So Paul has no way of knowing how to layout his screens.

Paul needed to set up the Layout grid in his Sketch file so it would replicate what our 12 column responsive grid would do at this viewport size (375dp).

The best way to achieve this for any viewport size is...

1. Download the Chrome plugin called OSX Resizer.
2. Open a GUI demo page in chrome e.g. - https://gel.westpacgroup.com.au/GUI/WBC/examples/tabcordions/4.1.0/ex8/demo/?v=0.2.0
3. Click the OSX Resizer button in the toolbar. This will open the demo page in little window with no browser buttons etc.
3. Resize the window to the desired viewport size.
4. Measure the column widths and and offsets.

Here's a screen grab showing the demo page at 375dp wide. All Paul needs to do is measure the grid widths etc. and enter them into the Layout setting in his sketch file.



You might find this useful.

Just an FYI.. Always use the dp size not the px size.

https://material.io/devices/

