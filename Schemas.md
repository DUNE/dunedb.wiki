# Internal Mongo Schemas


## Schema version 5


### Form
```
{
  // supplied by API:
  _id: <ObjectId>,    // Auto-set by Mongo, Includes insertion timestamp redundantly.
  recordType: "form",  // component, form, test, job
  collection: <string>, // which form collection this comes from.
  insertion: <insertion block>

  // Supplied by caller:
  validity: <validity block>
  formId: <string>   //  identifier for this form type
  formName: <string> //  Name of this form
  icon: <file reference>, // nice icon to display this thing with.
  tags: <array of string> // Category tags.  "Trash" = don't show this entry to users
  componentType: <string> // Applies to Test forms only; limits which Components have this as a test option.
  schema: {
    components:[...]
  }
  processes: { // optional
      <processId> : <algorithm,
      ...
  } 
}
```



















