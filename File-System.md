# Overview

The Source Academy makes use of [BrowserFS](https://github.com/jvilk/BrowserFS), an in-browser file system that emulates the [Node JS file system API](http://nodejs.org/api/fs.html) and supports storing and retrieving files from various backends.

## Accessing the File System

Much like the Redux store, the file system is initialised and injected near the root of the component tree through the use of a `FileSystemContext` (details on React contexts can be found [here](https://reactjs.org/docs/context.html)). Child components are then able to access the file system via:

```typescript
const fileSystem = useContext(FileSystemContext);
```

## Things to Note

* Not all backends support the synchronous versions of operations.
  When using a synchronous operation with a backend that does not support it, the error messages can be quite cryptic.
  The list of backends and their support of the various APIs can be found [here](https://jvilk.com/browserfs/1.4.1/#overview-of-backends).