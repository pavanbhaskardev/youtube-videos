# Linux users, groups and permissions

### Users

- When Linux is installed, it creates a default user called `root`.
- The `root` user has unrestricted privileges on the system.
- Every user in Linux is assigned a User ID (UID)

```
(0)          - root user (admin)
(1 - 999)    - service users (docker, redis, postgres etc...)
(from 1000)  - normal users (pavan, sateesh)
```

- Creating a user

```bash
# -m flag creates a folder with username in home directory
sudo useradd -m <username>
```

- Setting password to user

```bash
sudo passwd <username>
```

### Groups

- Groups exist so that we don’t manage permissions user‑by‑user.
- A file or directory can belong to one group, but many users can belong to that group.

```bash
# create group
sudo groupadd developers

# add user to groups
sudo usermod -aG developers ramu
```

### Permissions

In Linux, every file and directory has three permissions:

- read (r)
- write (w)
- execute (x)

Each file or directory:

- Belongs to one user (owner)
- Belongs to one group
- Has permissions defined for:
  - owner
  - group
  - others

#### Viewing permissions:

```
ls -l project

# Example output:
-rw-r--r-- 1 root root 29 Feb 5 12:45 deploy.sh
-rw-r--r-- 1 root root 5950 Feb 5 12:44 index.html
-rw-r--r-- 1 root root 8887 Feb 5 12:45 style.css
```

#### Understanding Output:

```
[1] [2]       [3] [4]  [5] [6]             [7]
-   rw-r--r-- 1   root root 29 Feb 5 12:45 deploy.sh
```

- [1] File type
  - `-` → regular file
  - `d` → directory
- [2] Permissions

```
rw- r-- r--
│   │   │
│   │   └─ others
│   └─ group
└─ owner

# Meaning here:

# Owner → read, write
# Group → read only
# Others → read only
```

- [3] Hard link count
- [4] Owner user (root)
- [5] Owner group (root)
- [6] File size (bytes)
- [7] File name

#### Changing Ownership (chown):

- `chown` is used to change the owner and group of a file or directory.

```bash
# -R applies changes recursively
sudo chown -R root:developers project
```

### Changing permissions (chmod):

- `chmod` controls what actions are allowed on a file or directory.

**Symbolic mode**

```bash
# u = user, g = group, o = others
chmod -R u=rw,g=r,o=r project
```

- user → read, write
- group → read
- others → read

**Numeric (octal) mode**

Permissions map to numbers:

- `r` → 4
- `w` → 2
- `x` → 1

```
Example:

user → rwx → 7
group → rw- → 6
others → --- → 0

chmod 760 deploy.sh
```
