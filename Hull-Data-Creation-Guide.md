![The hull data information for the Dotterel](images/walkthroughs/hullDataCreation_inspector.PNG)

Hull data files are found in Assets/GameData/Hulls.  To create a new one, right-click, Create > Celeritas > New Hull

Hulls data files are pretty simple!  All they contain is the layout of the hull - that is, where you can place modules in the ship.  In case you need a bigger grid than 9x9, it also has the layout resolution slider (must be an odd number).

Due to it being more effort to fix than it's worth, the grid is unfortunately 90 degrees off where you'd expect it to be, so you'll need to put it in 'sideways'.  Make sure to read the axis labels!

Current convention is to have your hull data as far back towards the 'back of ship' axis as possible - at least one module slot should be touching it! Additionally, try and center the layout on the left-right axis (on the default 9x9 grid, the center is row 4, due to 0-indexing).  This helps keep the hull centered in the ship - depending on whether or not it's an even or odd width, the x-position will be 0 or 0.5.  No need to fuss around to try and make things centered!

Other than those small notes, there's no other restrictions! The 9x9 grid is enough for all but two of our ships (which need 11x11 instead), so there's no need to go overboard, but it should work just fine for whatever you need!