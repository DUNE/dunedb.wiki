The database is designed to hold information about three kinds of entities that are associated with APA construction:

- [components](https://github.com/DUNE/dunedb/wiki/Components)
- [actions](https://github.com/DUNE/dunedb/wiki/Actions)
- [workflows](https://github.com/DUNE/dunedb/wiki/Workflows)

More detailed descriptions about each kind of entity can be found in their respective Wiki articles (please click on the links above).

Regardless of what kind of entity it is, each individual entity that is stored in the database has a corresponding **record**.  This is a JSON-formatted document containing all of the information associated with that entity - whether provided automatically by the database, or manually entered by a user.  Most of the information is common or equivalent across the different kinds of entities, but there are small differences - please see the following Wiki articles for full descriptions of exactly what is stored in each kind of entities' records:

- [component record fields](https://github.com/DUNE/dunedb/wiki/Component-Record-Fields)
- [action record fields](https://github.com/DUNE/dunedb/wiki/Action-Record-Fields)
- [workflow records](https://github.com/DUNE/dunedb/wiki/Workflow-Record-Fields)

## Entity Types

