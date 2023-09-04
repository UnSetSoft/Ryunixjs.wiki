## Errors

### CRA

#### Spawn

```
node:events:492
      throw er; // Unhandled 'error' event
      ^

Error: spawn cd ryunix-project && npm install @unsetsoft/ryunixjs ENOENT
    at ChildProcess._handle.onexit (node:internal/child_process:283:19)
    at onErrorNT (node:internal/child_process:476:16)
    at process.processTicksAndRejections (node:internal/process/task_queues:82:21)
Emitted 'error' event on ChildProcess instance at:
    at ChildProcess._handle.onexit (node:internal/child_process:289:12)
    at onErrorNT (node:internal/child_process:476:16)
    at process.processTicksAndRejections (node:internal/process/task_queues:82:21) {
  errno: -2,
  code: 'ENOENT',
  syscall: 'spawn cd ryunix-project && npm install @unsetsoft/ryunixjs',
  path: 'cd ryunix-project && npm install @unsetsoft/ryunixjs',
  spawnargs: []
}
```
Explanation: This is an error that can occur in some very rare cases. And it occurs when the directory or command does not exist. It can also be a child_process bug.

#### Outdated npx package

`If you think that npx did not update the package correctly, try using the following command npx @unsetsoft/create-ryunix-app@latest get`

Explanation: npx can detect that the current version is the latest and not show you that there is an update.



