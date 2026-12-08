# Linux Access Control Lists — Learning Notes

## Why I studied ACLs

After the [IT support and finance department permissions exercises](03-linux-users-groups-permissions.md), I wanted to understand what happens when ordinary owner/group/other permissions are not flexible enough.

These are **guided learning notes**, not evidence that I have completed an independent ACL configuration and access-test lab on the server.

## What an ACL adds

Traditional permission bits let me set access for the file owner, owning group and everyone else. An Access Control List (ACL) can add permissions for **specific named users or groups** without changing the file's owning group.

For example, a file could belong to `finance-team`, while one specific user outside that group receives read-only access through an ACL. The change would need testing with that account before I could claim it works.

## Commands and concepts practised

| Command or item | What I learned |
|---|---|
| `getfacl filename` | Inspects ACL entries on a file or directory |
| `setfacl -m` | Adds or modifies an ACL entry |
| `u:sarah:r--` | Example of a named-user ACL entry granting read permission |
| `mask::` | Limits the effective access of named users, named groups and the owning-group entry |
| `#effective:` | Can show fewer effective permissions than an entry appears to grant |
| `ls -l` showing `+` | Usually indicates extended ACL information is present |

A **syntax example** from guided practice (not a command/output pair recorded from my server):

```bash
getfacl example.txt
sudo setfacl -m u:sarah:r-- example.txt
```

The `-m` flag means *modify*. The `u:sarah:r--` entry grants the named user `sarah` read permission, subject to applicable ACL rules and access through parent directories.

### ACL masks and effective permissions

The ACL mask is important because a named user's entry may say `rw-` while the mask permits only `r--`. In that case, their **effective permissions** are read-only.

I also learned that directory access still depends on traversal permissions: an ACL on a file does not automatically grant a user access through every parent directory.

## How this connects to my previous work

In the finance department exercise, I used `chmod 750` and group ownership to control whether users could list a directory or create files. ACLs are a way to make exceptions more precisely when the owner/group/other model is insufficient.

## What remains to demonstrate

I still need an evidence-backed ACL lab in which I configure a named-user ACL, inspect the mask with `getfacl`, test access as different users, and document the actual outputs. Until then, this section is **conceptual and guided learning**, not a completed practical project.
