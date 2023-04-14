This page allows users to view information about a single action.  A particular action's information page may be accessed by clicking on any [hyperlinked]() action ID, or entering the action's ID into any action ID search box.  

An action's information page looks similar to the following:

![View-Action-Information](https://user-images.githubusercontent.com/1489680/211599475-90fe6534-a20c-4539-ba3a-f82a92a47ad4.png)

The top section of the page always shows common information about the action regardless of its type - its type name, ID, the full UUID of the component on which it was performed (and a direct link to that component's [information page](https://github.com/DUNE/dunedb/wiki/View-Component-Information)), whether the action is part of a workflow, and details about when and by who the action's information was last modified.  A button is also available for [performing a new action](https://github.com/DUNE/dunedb/wiki/Perform-Action-(Unspecified-Component)) of the same type as the one being viewed.

The second section of the page, denoted by the green-outlined form, displays the type form corresponding to the action's type, populated by any existing user-defined information.  Below this is an expandable list of all versions of this action (collapsed by default), each of which can be viewed by clicking the corresponding hyperlink.  Finally, this section of the page also includes buttons for [editing the action's information](https://github.com/DUNE/dunedb/wiki/Perform-or-Edit-Action-(Specified-Component)) and [viewing the action's full JSON record](https://github.com/DUNE/dunedb/wiki/View-Action-JSON-Record).

**Please note that editing action information through this interface page has been disabled for <u>actions whose type form includes the Number Array form component</u>**, due to a bug which results in data that has been previously entered into a Number Array being lost during editing.  Editing will be re-enabled when we are able to fix this issue.

## Add Images to Action Record

Certain action information pages will have an additional section similar to the following, located just below the green-outlined type form:

![Add-Images-to-Action-Record](https://user-images.githubusercontent.com/1489680/217118740-131f4535-a433-44bf-a915-d15897d57cd4.png)

This section allows users to add images to the action's record.  **Please note that <u>this functionality is only available for a small number of selected action types</u> - only actions of those types will have this section displayed on their action information page.  If this section does not appear on a particular action's information page, then it is of a type that does not permit images to be added.**

To add one or more images, the user should press the blue **`[Select Images]`** button, which will open a dialog box to allow images to be chosen from the user's local device.  Once chosen (and the dialog box is closed), the image file name(s) will be shown to the left of the selection button.  Once the user is happy with their choice of image(s), they must then press the **`[Confirm Upload]`** button - this will turn green when at least one image has been selected.

Once the images are successfully added to the action's record, they will be immediately viewable in the action's gallery, which can be seen by expanding the **`View Gallery`** list below the buttons (collapsed by default).  Please note that the gallery list will not be shown if there are no images currently present in the action record.

**Users should avoid adding too many images to a single action record - image data is <u>not</u> compressed, and so a record may become too large to reliable access if too much data is contained within it.  <u>We strongly recommend no more than 5 images per record, and a maximum individual image size of no more than 1MB.</u>**