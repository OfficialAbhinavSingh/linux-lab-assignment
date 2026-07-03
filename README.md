# Linux Lab Assignment (Modules 1-4)

Graded lab assignment covering Linux environment verification, permissions, filesystem links, I/O internals, and storage assessment.

## Structure

Each folder contains: commands run, real outputs, screenshots, generated files, and explanations after every command.

- **Q1_Linux_Environment** — Verifies user identity, groups, shell, working directory, workspace contents, and network connectivity. Output: `Environment_Report.txt`
- **Q2_Secure_Workspace** — Creates a project directory (`ProjectAlpha`) and locks down permissions (750 on project root, 700 on config) to demonstrate access control. Output: `Project_Workspace_Report.txt`
- **Q3_Link_Analysis** — Creates a file, a hard link, and a symbolic link; compares inode numbers and behavior after deleting the original. Output: `Link_Analysis_Report.txt`
- **Q4_IO_Investigation** — Inspects open file descriptors of a running process, demonstrates stdout/stderr redirection, and checks resource limits (`ulimit`). Output: `IO_Investigation_Report.txt`
- **Q5_Storage_Assessment** — Assesses disk devices, mounted filesystems, disk/inode usage, and documents findings using the `vi` editor. Output: `Storage_Assessment_Report.txt`

## Notes

All reports include the exact commands executed, real terminal output, and a short explanation of what each command does and what was observed.
