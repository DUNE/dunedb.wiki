A user may perform a new action on an existing component in one of two ways:

* by specifying the action type first, and then the UUID of the component on which the action is to performed
* by specifying the component first (via its UUID), and then the action type to be performed on that component

This Wiki page describes the second of these options, with the first one detailed [here](https://github.com/DUNE/dunedb/wiki/Perform-New-Action-(Unspecified-Component)).

A new action of a particular action type may be directly performed on a specified component by pressing the corresponding green button (labelled by the action type's name) at the bottom of the component's [information page](https://github.com/DUNE/dunedb/wiki/View-Component-Information).  This will redirect the user to a page similar to the following:

![Perform-New-Action-(Spec)](https://user-images.githubusercontent.com/1489680/210389548-4a181676-91e3-4bc8-885a-bbddb1f16d7f.png)

This is also the same page that the user will be redirected during the process of [performing an action on an unspecified component](https://github.com/DUNE/dunedb/wiki/Perform-New-Action-(Unspecified-Component)).

The new action's expected type, as well as the target component's full UUID and name (if one is available from its user-defined information), are all displayed at the top of the page.  Below this, the red-outlined form indicates where user-defined information about the action should be entered, with the specific layout of this form being dependent on the action type.  Required fields in the form (that is, those which must be filled before an action record can be entered into the database) will be indicated by a red asterisk next to the field's label. Fields with a white background can be changed directly by the user, whereas those with a grey background cannot - these will be automatically populated based on information entered elsewhere in the form. Additionally, depending on the specific action type in question, some fields may start with default (i.e. pre-entered) information which can be removed and/or changed as appropriate.

Once all required and other desired information has been entered into the form, the user must press the green **`[Submit Action Record]`** button at the bottom of the form to submit the new action record to the database. If the button is faded out and does nothing if clicked, this indicates that not all required information fields have been filled. Upon a successful submission, the user will then be automatically redirected to the new action's [information page](https://github.com/DUNE/dunedb/wiki/View-Action-Information).