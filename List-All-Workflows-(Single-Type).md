This page displays a list of the 200 most recently created and/or edited workflows in the database, **of a single workflow type**. The list page corresponding to a particular workflow type can be accessed by clicking the corresponding [hyperlinked]() workflow type name on the [List All Workflow Types](https://github.com/DUNE/dunedb/wiki/List-All-Workflow-Types) page.

The listing page looks similar to the following:

![List-All-Workflows-(Single-Type)](https://user-images.githubusercontent.com/1489680/210820744-e972900c-479a-4b40-b75d-9d0f62b0775d.png)

This is in fact the same interface page that is used for [listing all workflows across all types](https://github.com/DUNE/dunedb/wiki/List-All-Workflows-(All-Types)), but in this instance, all listed workflows now obviously have the same type.  For each one, its ID, associated component's name (if the first workflow step has been performed and the name is available in the component's user-defined information) or full UUID (if the first workflow step has been performed but no name is available), and status are also shown, together with a dark grey button that can be used to directly [view the workflow's full JSON record](https://github.com/DUNE/dunedb/wiki/View-Workflow-JSON-Record).

This page also contains a blue **`[Create New Workflow of This Type]`**, which allows the user to directly create a new workflow of the same type as those being listed.