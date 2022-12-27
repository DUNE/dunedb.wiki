## Interface Pages

**<u>Create a New Component of a given Type</u>**  
A new component of a particular component type can be created by pressing the **`[Create a New Component of this Type]`** button found on various pages in the interface.  This button will **always** be associated with a single, specific component type, depending on which interface page it is found on, and leads to a page where user-defined information about the component may be entered into the (initially empty) type form.  The specific information that may be entered depends entirely on the schema of the component type form being used.  The component creation page also displays some other information relating to the component record, such as version number, type form ID and name, etc. - this information **cannot** be changed by users.

Once all relevant information about the new component is entered and the 'Submit' button pressed, a new component record will be created, and the user will be redirected to the component's information page.

**<u>Component Information Page</u>**  
Each component in the database has a corresponding **component information page**, which displays key information about the component, as well as its QR code and a history of any actions that have been performed on it.  New actions may also be performed on the component directly from its information page as well.  **Note that the component information page does <u>not</u> display the entire contents of the component record - only the most important and generally useful information from it.**  Component information pages can be accessed by either clicking on any [hyperlinked](https://github.com/DUNE/dunedb/wiki/Components#in-the-interface) full UUID in the interface, or by scanning a component's QR code.

**<u>View a Component Record</u>**  
A component's full and complete database record may be viewed by pressing the **`[View JSON Record]`** button that can be found on any component information page, as well as various other pages in the interface.  (Note that the same button is also used in certain places for viewing action and/or workflow database records.)  The resulting page will show the entire JSON-formatted document for the component, but please note that **the component record <u>cannot</u> be edited from this page**.

**<u>Edit a Component Record</u>**  
User-defined component information - that is, the information that is entered into a component's type form at creation - can be edited at any time, and as many times as needed, by pressing the **`[Edit Component]`** button found on any component information page.  This leads to the same page as is used for component creation, but now with the current component information already filled in and available to be changed.  **Only <u>user-defined component information can be edited</u> - it is not possible for users to change record information that is automatically added by the database itself.**

Once all desired changes to the component information have been made and the 'Submit' button pressed, the component record will be updated, and the user will be redirected back to the component's information page.

**<u>View and Print QR Codes</u>**  
If multiple component QR codes are required to be printed, the **`[Print a set of the component's QR codes]`** button found on the component information page provides a page of six QR codes for the corresponding component.  All six QR codes are identical, and the page itself is pre-formatted and arranged for best layout on standard A4 paper - the user then only needs to print the page directly from their web browser.

**<u>View and Print a Component Summary</u>**  
A **component summary** provides a simplified overview of a particular component, together with summaries of any actions that have been performed on it.  Such summaries may be useful for printing out and keeping with a component during transportation, or as a convenient offline report of a completed assembly and its past activities, for example.  The **`[View and print the component's summary]`** button found on any component information page leads to the component's summary page, which has been pre-formatted and arranged for best layout on standard A4 paper - the user then only needs to print the page directly from their web browser.

At the time of this writing (October 2022), all component types share the same summary template, but it is possible - and indeed, probably more useful - for different component types to use bespoke summary templates, depending on what information is relevant and most useful for each one.  If this is something that you would like implemented, please contact one of the database development team.
