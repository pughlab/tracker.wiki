# Managing permissions

The tracker uses Apache Shiro to manage permissions. By default, they are stored in a simple database as a list of roles, with each role having an associated list of users and a list of permissions. 

Users are authenticated using an entirely separate component, so it is relatively simple to use, e.g., LDAP to authenticate users, and the tracker's fine-grained permissions to manage roles internally. 

## Permissions all have a form like:

*`permission`*:*`component`*

Permissions might be: 

 * `admin`
 * `read`
 * `write`
 * `download`

The components are a bit more variable. Studies will have a *`component`* of the study name, where views have a *`component`* of the study name hyphenated with the view name. 

The three main elements (but not values within them, of which more later) can all be replaced by wildcards using an asterisk `*`. 

## Example permissions

 * `read:*` -- enables read access to a study called `DEMO`
 * `read:track` -- enables read access to a view `track` in a study `DEMO`
 * `admin` -- enables admin access to a study
 * `*` -- enables all permissions to a study
