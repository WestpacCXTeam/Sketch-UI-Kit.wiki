## So here's the story...

Paul recently had to design some screens for a prototype he was building. He wanted the prototype to run on his iPhone 6 so he added the iPhone 6 artboard to his document - Awesome! This gave Paul the correct viewport size for iPhone 6 (375dp) however it didn't show the GUI's 12 column responsive grid. So Paul has no way of knowing how to layout his screens.

Paul needed to set up the Layout grid in his Sketch file so it would replicate what our 12 column responsive grid would do at this viewport size (375dp).

The best way to achieve this for any viewport size is...

1. Download the Chrome plugin called [OSX Resizer](https://chrome.google.com/webstore/search/OSX%20resizer?hl=en)
2. Open Chrome and go to a [GUI demo page](https://gel.westpacgroup.com.au/GUI/WBC/examples/tabcordions/4.1.0/ex8/demo/?v=0.2.0)
3. Click the OSX Resizer button in the toolbar. This will open the demo page in little window with no browser buttons etc.
3. Resize the browser window to your desired viewport size. This will show you exactly how the 12 column grid will respond at this size.
4. Measure the column widths and and offsets etc and enter them into your Sketch layout settings.

Done!

Here's a screen grab showing the demo page at 375dp wide. All Paul needs to do is measure the column widths and margins and enter the values into the Layout settings in his sketch file.

![Demo page screen grab](http://smashingmedia.com/clients/Westpac/github-wiki-images/GUI-Demo-375dp.png)

FYI - This is a great resource for [common device metrics](https://material.io/devices/)


