# Permissioning policies

The initial release of the platform will have a set of fixed
permissioned roles: super-user (SU), organisation administrator (OA),
project manager (PM), data collector (DC) and an "ordinary" user
(USER).

The following table and notes shows the assignment of permissions to
these fixed roles.  An "X" in a column indicates that the role has the
permission.  Numbers refer to notes below the table.


| **Action**         | **SU** | **OA** | **PM** | **OU** |  None  |
| :----------------- | :----: | :----: | :----: | :----: | :----: |
| *Organizations*    |        |        |        |        |        |
| `org.list`         |        |        |        |        |        |
| `org.view`         |        |        |        |        |        |
| `org.create`       |        |        |        |        |        |
| `org.update`       |        |        |        |        |        |
| `org.archive`      |        |        |        |        |        |
| `org.unarchive`    |        |        |        |        |        |
| `org.users.list`   |        |        |        |        |        |
| `org.users.add`    |        |        |        |        |        |
| `org.users.remove` |        |        |        |        |        |
