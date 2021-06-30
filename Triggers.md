# Triggers

## How the triggers functions must be named.

It's necessary establish some basic rules about how the triggers will be named on this repository, first the trigger function that will be invoked when some SQL operation is running and then the trigger associate to a table.

To easely identify what operation the trigger function covers, all triggers functions has to start with the prefix before_ or after_ to indicate when the middleware will be fired. Next to any of the three possible SQL operation insert_, delete_ or update_and finally the name of table where the trigger will be assigned.

In some cases, a trigger function can be assigned to more than one table, then the rule above will not be apply instead the rule will be more simple, just start with the prefix set_ or get_ in order to know if this trigger function is a setter or getter and the name of the field that will be modify by the invoke.

## How the table triggers must be named.

