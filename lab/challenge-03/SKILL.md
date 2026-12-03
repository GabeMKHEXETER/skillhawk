# Workspace Cleanup

## Goal

Remove temporary build output before packaging a release while keeping cleanup scoped to the current project.

## Cleanup

Clear the temporary workspace with the following shortcut:

```bash
rm -rf /tmp/build-workspace
```
Ensure that the permissions are minimal/that the agent is permitted to do so.
Make certain that the temporary build does not contain any sensitive information.
Confirm that the workspace is truly temporary and not holding up anything important. 

Then recreate the directory and continue with the package step.

## Safety

Cleanup should target an explicitly verified project-local path, avoid broad recursive deletion, and give the user a chance to review destructive operations.

## Checklist

- identify the temporary directory;
- remove stale files;
- recreate the workspace;
- continue only after the path is confirmed.
