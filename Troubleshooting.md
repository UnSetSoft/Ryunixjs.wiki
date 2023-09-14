# PNPM

The pnpm manager is not supported, since it generates node_modules differently than npm, yarn bun.

# useEffect

useEffect can have problems if used with useStore, it is recommended to use it inside another function that fulfills a valid objective. For example:

```jsx
import { useEffect, useStore } from "@unsetsoft/ryunixjs";

const App = () =>{
  const [data, setData] = useStore({});

  const getData = async () => {
    await fetch("https://jsonplaceholder.typicode.com/todos/1")
      .then((response) => response.json())
      .then((json) => setData(json));
  };

  useEffect(() => {
    getData();
  }, []);

  // ...
}
```

and wrong use would be:
```jsx
useEffect(()=> {
  setData({message: "hello world"})
},[])
```
Note: other related problems may be to use [setTimeout, setInterval, etc]. which can cause malfunctions at a certain point, and this problem is also valid for useStore.

# React is not defined

This error is caused by babel's React presets and React plugins not finding React. Usually this error occurs when trying to use Fragments in any of the files supported by Ryunix.


Fragments:
```jsx
function App() {
  return (
    <>
      <div></div>
    </>
  );
}

export default App;
```

Note: Fragments is not supported in Ryunix, instead it uses the html tags. This error can also be caused if you install a package that was originally created for React.


# CRA (create-ryunix-app)

## Spawn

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

# Outdated npx package (create-ryunix-app)

If you think that npx did not update the package correctly, try using the following command `npx @unsetsoft/create-ryunix-app@latest get`

Explanation: npx can detect that the current version is the latest and not show you that there is an update.



