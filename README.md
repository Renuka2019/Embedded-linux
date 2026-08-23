# Embedded-linux packages

This GitHub repo is the **package store** (same idea as CVS).

Each folder is **one package**:

```
hello-mcp/
  hello-mcp.spec     ← build instructions (name, version, how to compile)
  SOURCES/           ← source files (or a tarball)
```

## What is already complete (source is in git)

| Package | What it is |
|---|---|
| **hello-mcp** | Small C program. Customer asked for a package we did not have. |
| **mcp-banner** | Small script that prints a banner. |

These two can be built by Yocto **right now**.

## Other folders (basic Linux tools)

bash, busybox, openssh, coreutils, linux, …  

Each has a **spec** and a `source.json` (where to download the public tarball).  
They are **not** copied from company CVS or from Red Hat customer portal.

## Do not change

- Do not copy files from internal CVS into this repo.
- Do not upload RHEL Customer Portal RPMs.
- Do not call this "RHEL".
