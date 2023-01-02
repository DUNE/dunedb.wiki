## Common Record Fields
Every action record in the database will <u>always</u> contain the fields described below.  **Unless otherwise indicated, all fields are automatically added by the database when the action is first performed, or updated as appropriate when the action is edited.**

* ```_id``` [string] : 24 alphanumeric characters, unique to each version of every action record
* ```recordType: "action"``` [string] : indicates what type of record this is (fixed value)
* ```actionId``` [string] : 24 alphanumeric characters, identical across all versions of a single action record
* ```typeFormId``` [string] : the type form ID, value dependent on which action type form is used to perform the action
* ```typeFormName``` [string] : the type form name, value dependent on the ```typeFormId``` above
* ```componentUuid``` [string] : 32 alphanumeric characters, the full UUID of the component on which this action was performed
* ```data``` [object] : <u>**information about the action that is entered by the user into the action type form during initial action performance and/or later editing**</u>, except for the following sub-fields which are automatically set by the database:
    * ```data.submit: true``` [bool] : a flag to confirm submission of the record to the database (fixed value)
* ```insertion``` [object] :
    * ```insertion.insertDate``` [string] : the date and time when the action record was last edited
    * ```insertion.ip``` [string] : the IP address of the device from which the action record was last edited
    * ```user``` [object] :
        * ```user.user_id``` [string] : the Auth0 ID of the user who last edited the action record
        * ```user.displayName``` [string] : the Auth0 display name of the user who last edited the action record
        * ```user.emails``` [list of strings] : a list of all email addresses associated with the user who last edited the action record (from the user's Auth0 account)
* ```validity``` [object] :
    * ```startDate``` [string] : the date and time when this version of the action record was created (i.e. when the action record was last edited)
    * ```version``` [integer] : the version number of this version of the action record
    * ```ancestor_id``` [string] : the ```_id``` string of the **previous** version of this action record (or ```null``` if this is the first version)

## Optional Record Fields
In addition to the above fields, an action record may also contain one or more of the following fields, depending on the exact circumstances of how and from where in the interface the action is performed.  As above, **unless otherwise indicated, all fields are automatically added and/or updated by the database when the action is first performed and/or edited.**

* ```workflowId``` [string] : 24 alphanumeric characters, used only by **actions created via workflows**, this contains the ```workflowId``` of the originating workflow 
