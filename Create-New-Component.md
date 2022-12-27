A new component of a particular component type can be created by pressing the blue **`[Create a New Component of this Type]`** button found on various pages in the database interface.  This button will **always** be associated with a single specific component type, which can be determined based on the context of the button.

When this button is pressed, the user will be automatically directed to a page similar to the following:

![Create-New-Component](https://user-images.githubusercontent.com/1489680/209697993-0926ef4d-fe97-40e5-9b25-9d8a657594c1.png)

The new component's expected type and (newly generated) full UUID are displayed at the top of the page.  Below this, the red-outlined form indicates where user-defined information about the component should be entered, with the specific layout of this form being dependent on the component type.  Required fields in the form (that is, those which **must** be filled before a component record can be entered into the database) will be indicated by a red asterisk.

Once all required and other desired information has been entered into the form, users must press the green **`[Submit Component Record]`** button at the bottom of the form to submit the new component record to the database.  If the button is faded out and does nothing if clicked, this indicates that not all required information fields have been filled.  Upon a successful submission, the user will then be automatically redirected to the new component's [information page](https://github.com/DUNE/dunedb/wiki/View-Component-Information).
