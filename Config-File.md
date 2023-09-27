Ryunix will search for "ryunix.config.js" in the root of the project, if not found it will apply the default settings.

```js
// ./ryunix.config.js
module.exports = {
  buildDirectory: ".ryunix", // you can edit the name or location of the folder e.g. "dist" or "/test/dist". it is important not to add "/" at the end.
  appDirectory: "src", // you can edit the name or location of the folder e.g. "app" or "/test/app". it is important not to add "/" at the end.
  publicDirectory: "public",  // you can edit the name or location of the folder e.g. "resorces" or "/test/resorces". it is important not to add "/" at the end.
};
```

this file not only makes it easier to rename directories or change their location, but also makes it easier to use ryunix in subdirectories, for example:

```js
// ./ryunix.config.js
module.exports = {
  buildDirectory: "test/.ryunix",
  appDirectory: "test/src", 
  publicDirectory: "test/public",
};
```

**Notes:** `buildDirectory` cannot be `buildDirectory:".ryunix"` if appDirectory and publicDirectory point to a subdirectory. it is required to point to the subdirectory.
