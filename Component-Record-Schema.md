# Component Record Schema

## Common Record Fields
Every component record in the database will <u>always</u> contain the fields described below.  **Unless otherwise indicated, all fields are automatically added by the database when the component is created and/or edited.**

* ```_id``` [string] : 24 alphanumeric characters, different for every version of every component record
* ```recordType: "component"``` [string] : indicates what type of record this is (fixed value)
* ```componentUuid``` [string] : 32 alphanumeric characters, common to all versions of a single component record
* ```shortUuid``` [string] : 20 to 22 alphanumeric characters, derived directly from the ```componentUuid```, only used by component QR codes
* ```formId``` [string] : the type form ID, dependent on which specific component type form is used to create the component
* ```formName``` [string] : the type form name, dependent on the ```formId``` above
* ```data``` [sub-record] : <u>**information about the component that is entered by the user into the component type form during creation and/or editing**</u>, except for the following fields which are automatically set by the database:
    * ```data.submit: true``` [bool] : flag to confirm submission of the record to the database (fixed value)
    * ```data.typeRecordNumber``` [integer] : a counter of which number component record this is of this particular component type (for example, the second component created with ```formId: X``` will have ```data.typeRecordNumber = 2```, as will the second component created with ```formId: Y```), value set at component creation.  **Note that this field is <u>not</u> present for components submitted through the M2M system.**
* ```insertion``` [object] :
    * ```insertion.insertDate``` [string] : the date and time when the component record was last edited (this should be the same as the ```validity.startDate```)
    * ```insertion.ip``` [string] : the IP address of the device from which the component record was last edited
    * ```user``` [object] :
        * ```user.user_id``` [string] : the Auth0 ID of the user who last edited the component record
        * ```user.displayName``` [string] : the Auth0 display name of the user who last edited the component record
        * ```user.emails``` [list of strings] : a list of all email addresses associated with the user who last edited the component record
* ```validity``` [object] :
    * ```startDate``` [string] : the date and time when this version of the component record was created (this should be the same as the ```insertion.insertDate```)
    * ```version``` [integer] : the version number of this version of the component record
    * ```ancestor_id``` [string] : the ```_id``` string of the **previous** version of this component record (or ```null``` if this is the first version)

## Optional Record Fields
In addition to the above fields, a component record may also contain one or more of the following fields, depending on the exact circumstances of the component's creation and/or related actions.  As above, **unless otherwise indicated, all fields are automatically added by the database when the component is created and/or edited.**

* ```workflowId``` [string] : 24 alphanumeric characters, if this component was created via a workflow, this contains the ```workflowId``` of that workflow 
* ```data.subComponent_fullUuids``` [list of strings] : if this component is a batch of sub-components, this contains the ```componentUuid``` of all sub-components (which are generated automatically by the database upon creation of the originating batch)
* ```data.subComponent_shortUuids``` [list of strings] : if this component is a batch of sub-components, this contains the ```shortUuid``` of all sub-components (derived directly from the values in ```data.subComponent_fullUuids```
* ```data.subComponent_typeRecordNumbers``` [list of integers] : if this component is a batch of sub-components, this contains the ```data.typeRecordNumber``` of all sub-components
* ```data.fromBatch``` [string] : 36 alphanumeric characters, if this component was created as a sub-component of a batch, this is the ```componentUuid``` of the originating batch
* ```reception``` [object] : used only by **Geometry Boards**, this field is automatically populated (and updated) for all geometry boards in a given 'Board Shipment' type component when a 'Board Reception' action is performed on the latter
    * ```location``` [string] : the location at which this geometry board was most recently received
    * ```date``` [string] : the date and time when this geometry board was received at the location specified in ```reception.location```
