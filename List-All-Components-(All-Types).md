This page displays a list of the 200 most recently created and/or edited components in the database, **across all component types**.  It can be accessed by clicking the **`Components`** header in the interface's sidebar.

The listing page looks similar to the following:

![List-All-Components-(All-Types)](https://user-images.githubusercontent.com/1489680/211598582-ffaea5bc-8e86-4c1b-9b44-23545f8969f4.png)

The components are listed with the most recently modified at the top.  For each one, the component type, name (if available in its user-defined information) or full UUID (if not), and last modification date are shown, together with a dark grey button that can be used to directly [view the component's full JSON record](https://github.com/DUNE/dunedb/wiki/View-Component-JSON-Record).

Depending on the component type, certain components' names may appear shortened for better clarity.  For example, for a component whose name is in the DUNE PID format of `D00300200001-00024-UK118-010000`, this listing page will show its name as more simply `00024-UK`.  This is purely a display change - much of the information contained in the DUNE PID format is not necessarily relevant during normal DB usage, and the component's name remains unchanged in its record.