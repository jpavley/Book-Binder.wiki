# Original design

In the original design, the only wireframe created before coding was a visualization of the Summary View. Each series has its own section with enough clues to identify that series (title, publisher, era). Owned issue IDs are displayed in blue. Tracked, but unowned issue IDs are display in red with underlines. Touching an issue ID of either type segues to the detail view. The first item in a section (...) opens that section's edit view. The last item in a section (+) adds a new issue to the series with a touch.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/UX%20for%20Book%20Binder%20Summary%20View.png]]

# MVP 0.1

## Summary View

This is fairly religious express of the original design wireframe with standard iOS controls. It's a little bit simplified with a series title and era at the section headline and the publisher as the section subhead.

the "+" button in the navigation bar might mean add a work or add series.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/Screen%20Shot%202018-11-18%20at%2011.56.43%20AM.png]]

## Detail View

The original design didn't worry about detail view so it was slapped together and needs much more attention! However, the basic features on the screen and express with standard iOS controls:

- The navigation bar enables the user to return to the summary view and displays the title "book". This should probably be the title of the work.
- At the top of the view is a headline with the title of the work and subhead with the name of publisher and era of the work. This doesn't match the current summary view and needs to be updated. Much depends on what I do with the title in the Navbar. There isn't much room in the Navbar for long work titles.
- In the center of the view is a photo of the work's cover. The image displayed is a placeholder that will be used if the user doesn't have a cover photo for this work. I'm thinking of providing a different placeholder for each major publisher.
-  Below the cover photo is a hodgepodge of controls that display the series volume number, the work's issue number, the works variant letter, and a switch that both indicates and controls ownership. 

Clearly the volume number needs to go away or up above. These days most comic book series don't use volume numbers property. Each volume is volume 1 even thought the series has been restarted. Volume number is only interesting in the case where it's used to indicate the era of a series.