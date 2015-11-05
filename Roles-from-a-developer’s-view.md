Roles are represented as relationships called “has_role” between users and role objects. At any
given time, a user has either zero or one role relationship (multiple roles per user is not
supported). If a user does not have a role relationship, he/she will automatically be associated
with one of the default roles – more on that in the “Default roles” chapter.

In the current (1.0.0) version, role objects are automatically created from the role configuration
array. Whenever there is a change to the configuration array, the role objects will be updated
accordingly, without the need of running any upgrade script manually. However, the role changes
will not take effect until you reload any page on the site as a site administrator after saving the
role changes. The new page request will initiate an update to all role configurations, but **this will
only work if you are logged in as admin**.

Removing a role from the configuration array will not remove the corresponding role object. Only
permission changes to existing roles will be updated, and new roles will be created automatically.
To completely remove and replace all role objects with a new configuration set, disable, then reenable
the roles plugin. Note that this will also destroy any user <-> role relationship, i.e. all
users will lose their present role. Warning: This means that developers need to be especially
careful when modifying the roles plugin code in environments with existing roles since Elgg may
automatically disable the plugin if it cannot start. If you’re unhappy with this behavior, just
remove the relevant part from activate.php – it’s only a couple of lines of code.