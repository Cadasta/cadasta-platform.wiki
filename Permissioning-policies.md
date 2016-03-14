# Permissioning policies

The initial release of the platform will have a set of fixed
permissioned roles: super-user (SU), organisation administrator (OA),
project manager (PM), data collector (DC) and an "ordinary" project
user (PU).  In addition, there is a "default" policy applied to all
users: for users not assigned other more specific roles, this policy
lists all of the permissions that the user has; for users assigned
more specific roles as well, the default policy lists the permissions
available to the user for all entities not covered by a more specific
assigned policy.  (This means that the default policy should be
assigned to all users at creation; subsequent assignment of roles to
users supplements the permissions provided by the default policy.)

The roles have the following properties:

 * The super-user (SU) role is platform-wide: if this role is assigned
   to a user, the user acquires wide permissions for all entities
   stored on the platform.

 * The organisation administrator (OA) role is specific to a single
   organisation: when this role is assigned to a user, the
   organisation in question must be specified and the user acquires
   permissions only for entities that are part of that organisation.

 * The project manager (PM), data collector (DC) and "ordinary"
   project user (PU) roles are specific to a single project within a
   single organisation: when any of these roles are assigned to a
   user, the organisation and project in question must be specified
   and the user acquires permissions only for entities that are part
   of that project within that organisation.

The following table and notes show the assignment of permissions to
these fixed roles.  An "X" in a column indicates that the role has the
permission generally, an "O" in a column indicates the the role has
the permission for a specified organisation, a "P" in a column
indicates the role has the permission for a specified project within a
specified organisation, and numbers refer to notes below the table.


| **Action**                 | **SU** | **OA** | **PM** | **DC** | **PU** |  None  |
| :------------------------- | :----: | :----: | :----: | :----: | :----: | :----: |
| *Organizations*            |        |        |        |        |        |        |
| `org.list`                 |    X   |    X   |    X   |    X   |    X   |    X   |
| `org.view`                 |    X   |    X   |    X   |    X   |    X   |    X   |
| `org.create`               |    1   |    1   |    1   |    1   |    1   |    1   |
| `org.update`               |    X   |    O   |        |        |        |        |
| `org.archive`              |    X   |    O   |        |        |        |        |
| `org.unarchive`            |    X   |    O   |        |        |        |        |
| `org.users.list`           |    X   |    O   |        |        |        |        |
| `org.users.add`            |    X   |    O   |        |        |        |        |
| `org.users.remove`         |    X   |    O   |        |        |        |        |
|                            |        |        |        |        |        |        |
| *Projects*                 | **SU** | **OA** | **PM** | **DC** | **PU** |  None  |
| `project.list`             |    X   |    X   |    X   |    X   |    X   |    X   |
| `project.view`             |    X   |    X   |    X   |    X   |    X   |    X   |
| `project.view_private`     |    X   |    O   |    2   |        |        |        |
| `project.create`           |    X   |    O   |        |        |        |        |
| `project.update`           |    X   |    O   |    P   |        |        |        |
| `project.archive`          |    X   |    O   |        |        |        |        |
| `project.unarchive`        |    X   |    O   |        |        |        |        |
| `project.users.list`       |    X   |    O   |    P   |        |        |        |
| `project.users.add`        |    X   |    O   |    P   |        |        |        |
| `project.users.remove`     |    X   |    O   |    P   |        |        |        |
| `project.resources.list`   |    X   |    O   |    P   |    P   |        |        |
| `project.resources.create` |    X   |    O   |    P   |    P   |        |        |
| `project.resources.delete` |    X   |    O   |    P   |    P   |        |        |
|                            |        |        |        |        |        |        |
| *Users* (3)                | **SU** | **OA** | **PM** | **DC** | **PU** |  None  |
| `user.list`                |    X   |        |        |        |        |        |
| `user.update`              |    X   |        |        |        |        |        |

1. Any user can create a new organisation.  When a new organisation is
   created, the creating user is assigned the OA role for the new
   organisation.
2. A PM may view private projects that they created, but no others.
3. These are administrative actions allowing access to private user
   data (email, real names, etc.) and so are restricted to
   super-users.
