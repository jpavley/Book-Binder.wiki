# Original design

In the original design, the only wireframe created before coding was a visualization of the Summary View. Each series has its own section with enough clues to identify that series (title, publisher, era). Owned issue IDs are displayed in blue. Tracked, but unowned issue IDs are display in red with underlines. Touching an issue ID of either type segues to the detail view. The first item in a section (...) opens that section's edit view. The last item in a section (+) adds a new issue to the series with a touch.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/UX%20for%20Book%20Binder%20Summary%20View.png]]

# MVP 0.1

## Summary View

This is fairly religious express of the original design wireframe with standard iOS controls. It's a little bit simplified with a series title and era at the section headline and the publisher as the section subhead.

the "+" button in the navigation bar might mean add a work or add series.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/mvp_0_1_screenshots/Screen%20Shot%202018-11-18%20at%2011.56.43%20AM.png]]

## Detail View

The original design didn't worry about detail view so it was slapped together and needs much more attention! However, the basic features on the screen and express with standard iOS controls:

- The navigation bar enables the user to return to the summary view and displays the title "book". This should probably be the title of the work.
- At the top of the view is a headline with the title of the work and subhead with the name of publisher and era of the work. This doesn't match the current summary view and needs to be updated. Much depends on what I do with the title in the Navbar. There isn't much room in the Navbar for long work titles.
- In the center of the view is a photo of the work's cover. The image displayed is a placeholder that will be used if the user doesn't have a cover photo for this work. I'm thinking of providing a different placeholder for each major publisher.
-  Below the cover photo is a hodgepodge of controls that display the series volume number, the work's issue number, the works variant letter, and a switch that both indicates and controls ownership.
- In the toolbar at the bottom is a trash button for deleting the work from the series, a camera button for adding a cover photo, and a plus button for, perhaps, adding another issue to the series.

Clearly the volume number needs to go away or up above. These days most comic book series don't use volume numbers property. Each volume is volume 1 even thought the series has been restarted. Volume number is only interesting in the case where it's used to indicate the era of a series.

The issue number and variant letter should be merged into a single field because that is how comic book sellers ID works: Fantastic Four issue 5 with variant cover b is listed as "Fantastic Four 5b. 

The delete button is problematic and needs to go away. It could mean "don't track this issue" or "this issue number was skipped". Both concepts are tricky and don't need a single touch to implement them. It's too easy to untrack an issue and hard to get it back.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/mvp_0_1_screenshots/Screen%20Shot%202018-11-18%20at%2011.56.54%20AM.png]]

# MVP 0.2

The Book Binder UX changed dramatically with MVP 0.2. I realized several revelations after implementing the original design, show it around, and attending an Apple Enterprise Design Lab:

- First, given the random nature of issue numbering and variant editions and the lack of an identification standard there is no way I can reliably predict the number and designations of issues between a "first issue" and a "current issue"
- Second, I was trying to "boil the ocean". I needed to focus on the "golden thread" for the Book Binder main use case: Snap a photo of a comic, add it to a collection, starting tracking.
- Third, that standard UIKit views were my best bet in accomplishing the second revelation. I don't need to create new bespoke views, I need to figure out how to use the standard views better!

Thus the MVP 0.2 incarnation of Book Binder looks a lot like Apple's Photos App only focused on comic book collecting.

BTW, I've seen a few other comic book collecting apps, like CLS Comics and Midtown Comics. They are backed by databases and do what I thought Book Binder needed to do. CLS Comics and Midtown Comics are great at their jobs, enabling the user to search for characters and artists or purchase specific issues. Book Binder is not a replacement. Most importantly I don't don't to have a backend or server-side database for Book Binder.

## Summary View

The Book Binder summary view displays comic book covers organized by series. No other details. Users can edit a series, add a series, add an issue to a series, and snap a cover. Faded covers represent issues that are no owned by the user. Touching a cover takes the user to the detail view for that issue.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/mvp_0_2_screenshots/IMG_0448.png]]

### Add Issue Popover View

Touching the "+" button, which occupies that last cell of a series, opens the Add Issue Popover View where the user can add an issue to the associated series. The user can give that issue a number, variant info, and a cover.

For all popover views the background view is blurred so that the user understands the context: A popover is not a new view, it's an extension of the current view. 

(Screenshot TBD)

## Add/Edit Series Popover View

Touching the Edit Button in a series header or the "+" button in the toolbar opens the Add/Edit Series Popover View where the user can can edit an existing series or add a new series. Series info includes publisher name, series name, era year, and a default cover image.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/mvp_0_2_screenshots/IMG_0449.png]]

## Detail View

The Book Binder MVP 0.2 detail view has not changed much from MVP 0.1: 

- The cover image is larger.
- The layout is less cluttered.

Detail view commands:
- Toggling the owned switch off fades the cover image out, Toggling it on removes the fade. This alpha value of the cover image, related to ownership, is respected by the summary view.
- The Trash Button deletes the issue.
- The Camera Button lets the user take a photo or use a an image from the user's phone's photo library for the cover.
- The Edit Button lets the user edit the metadata of the issue.
- Shaking the phone undoes a delete or edit command.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/mvp_0_2_screenshots/IMG_0450.png]]

## Edit Issue Popover View

Touching the Edit Button on the detail view opens the Edit Issue Popover View. Here the user can change the issue number and variant info as well as use a new photo to represent the cover image.

[[https://github.com/jpavley/Book-Binder/blob/master/UX%20Designs/mvp_0_2_screenshots/IMG_0451.png]]