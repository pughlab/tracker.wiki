# Managing permissions

The tracker uses Apache Shiro to manage permissions. By default, they are stored in a simple database as a list of roles, with each role having an associated list of users and a list of permissions. 

Users are authenticated using an entirely separate component, so it is relatively simple to use, e.g., LDAP to authenticate users, and the tracker's fine-grained permissions to manage roles internally. 

## Permissions all have a form like:

*`type`*:*`permission`*:*`component`*

Where *`type`* is, e.g.,:

 * `study`
 * `view`

Permissions might be: 

 * `admin`
 * `read`
 * `write`
 * `download`

The components are a bit more variable. Studies will have a *`component`* of the study name, where views have a *`component`* of the study name hyphenated with the view name. 

The three main elements (but not values within them, of which more later) can all be replaced by wildcards using an asterisk `*`. 

## Example permissions

 * `study:read:DEMO` -- enables read access to a study called `DEMO`
 * `view:read:DEMO-track` -- enables read access to a view `track` in a study `DEMO`
 * `study:admin:*` -- enables admin access to all studies
 * `study:*:DEMO` -- enables all permissions to the study `DEMO`

Sadly, because wildcards aren't allowed in the middle of a component, you can't use permissions like: `view:read:DEMO-*` (to allow read access to all views of one particular study). Fortunately this is not an especially common need, as `study:read:DEMO` provides read access to the entire study without needing to use wildcards in this way. And, for security, it is best to keep wildcard usage to restricted roles, as they tend to acquire access to new data without explicit authorization. 

## Managing roles

Roles can be managed from the `Manage roles` menu, which is only enabled for system administrator users. 

System administrator users aren't managed through this permission system, by the way. They are authorized directly by a `ROLE_ADMIN` in Apache Shiro's configuration. 