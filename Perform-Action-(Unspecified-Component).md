A user may perform a new action on an existing component in one of two ways:

* by specifying the action type first, and then the full UUID of the component on which the action is to performed
* by specifying the component first (via its full UUID), and then the action type to be performed on that component

This Wiki article describes the first of these options, with the second one detailed [here](https://github.com/DUNE/dunedb/wiki/Perform-or-Edit-Action-(Specified-Component)).

A new action of a particular action type may be performed without first specifying the component by pressing the corresponding blue **`[Perform Action on Component]`** button on the [List All Action Types](https://github.com/DUNE/dunedb/wiki/List-All-Action-Types) interface page.  The user will then be taken to the following page:

![Perform-New-Action-(Unspec)](https://user-images.githubusercontent.com/1489680/210389406-d9587e7a-4f25-47c0-9ff0-afd7a64f5a00.png)

The action's type is shown at the top of the page.  The user must now enter the intended component's full UUID into the input box.  This can be either done manually, or by scanning the component's QR code as instructed.  Once a valid UUID is entered, the user will be automatically redirected to the interface page for [performing an action on a specified component](https://github.com/DUNE/dunedb/wiki/Perform-or-Edit-Action-(Specified-Component)).