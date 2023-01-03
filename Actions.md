Actions are one of the two base entities in the database (the other being [components](https://github.com/DUNE/dunedb/wiki/Components)).  An action is generically defined as <u>**something which is done to a component**</u>, but the component itself (and/or its corresponding database record) may or may not always be changed by the action.  For example, all of the following are considered to be actions:

* performing measurements on a component (i.e. checking the length of an APA frame, or combined QA/QC inspections of grounding meshes)
* administrative responsibilities (i.e. recording that a shipment of geometry boards has been received at some destination)
* physically changing a component but not creating a new component (i.e. attaching tooth strips to a geometry board)
* combining components as a step towards creating a new component of a different type (i.e. installing geometry boards onto an APA frame as part of creating a fully assembled APA)

Each individual action that is entered into the database has a corresponding 'action record', which is a JSON-formatted document containing all of the information relating to the action ... whether added by a user or provided automatically by the database itself.  Please see the [Action Record Fields](https://github.com/DUNE/dunedb/wiki/Action-Record-Fields) Wiki article for a full description of the possible information that a single action record may contain.

In contrast to components, actions only have a single identifier - the **ID**.  This is a 24 character alphanumeric string that is generated automatically by the database when the action is first performed, and immediately saved into the action record.  The ID remains uniquely associated with the action regardless of any later editing of the action record (i.e. it is the same across all versions of a single action), and it cannot be changed after it has been generated and associated with the action.
