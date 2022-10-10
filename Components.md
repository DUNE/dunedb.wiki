## Introduction
Components are one of the two base entities in the database (the other being actions).  A component is defined as one of the following:

* <u>a single physical object</u> (for example, a geometry board)
* <u>a group or assembly of physical objects</u> that can itself be considered as a singular entity (for example, a shipment of geometry boards, or a fully assembled APA).  The objects making up the group or assembly do not have to be identical, nor do they have to be single components already recorded in the database

Every component in the database is associated with a unique, and fixed, identifier known as an **UUID** - a 36 character alphanumeric string of the form ```xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx``` which is generated automatically by the database itself upon creation of a new component.  By way of encoding this UUID in a compacted visual format, each component is also associated with a unique **QR code** that can be scanned using any capable device to immediately access the component's main information page.


## What can you do with components?
