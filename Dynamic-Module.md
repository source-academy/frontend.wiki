Dynamic Module aims to enhance Side Content flexibility and capabilities, as well as to make each Side Content Tab to be able to load dynamically based on the program ran.

The __spawning__ and __despawning__ of module tab will be triggered whenever a program is evaluated, regardless whether it is from the REPL or the Editor.

# User Guide/Module Creator Guide

### 1. Creating a New Module

Side Content accept `SideContentTab` (defined at `src/commons/sideContent/SideContentTypes`). As such, the module tab must be packaged into this `SideContentTab` for it to be integrated into Side Content.

1. Create a new `.ts` file, prepend the name file with `SideContent` and save it under `src/commons/sideContent/`.
2. Create a (preferably functional) React component.
3. Create a separate function that specify when to spawn the module OUTSIDE the React component, following the signature `(debuggerContext: DebuggerContext) => boolean`.
4. Wrap the React component into type of `SideContentTab`, and is ready to be integrated.

### 2. Accessing Data

> ❕ Any call to the backend (e.g. from [modules](https://github.com/source-academy/modules) repo, or anywhere else) must be handled by the module creator themselves.

The information of the raw code, external libraries used, context (among other things) are packaged into `debuggerContext` and stored at the application store, specifically at `state.workspaces.<YOUR CURRENT WORKSPACE LOCATION>.debuggerContext`, e.g. `state.workspaces.playground.debuggerContext`.

The most up-to-date definition of `debuggerContext` is defined at `src/commons/workspace/WorkspaceTypes.ts`.

```
export type DebuggerContext = {
  result: any;
  lastDebuggerResult: any;
  code: string;
  context: Context;
  workspaceLocation?: WorkspaceLocation;
};
```

By default, all integrated module tab will receive a `props.workspaceLocation` as one of its props. By using this, it is possible to access the `debuggerContext`. Of course, being a React component, we can also access anything under the store.

Below is an example of how to access the `debuggerContext`.

```
const SideContentSampleTab = (props: any) => {
  let workspaces = useSelector((state: OverallState) => state.workspaces);

  // Require workspace location
  if (!props.workspaceLocation) {
    return <></>;
  }
  const debuggerContext = workspaces[props.workspaceLocation].debuggerContext;
  
  ... more code ...
}
```

### 3. Integration into Source Academy

1. Open `src/commons/sideContent/SideContentHelper.ts`.
2. Import your `SideContentTab`, e.g. `yourOwnTab: SideContentTab` and include it into the array `potentialTabs`.
> e.g. `potentialTabs = [sampleTab, yourOwnTab]`.

### 4. Module Tab Template

We provide sample code as a template. Below, the module tab is spawned when program output is `sample`, and despawned when program output is `unsample`. It simply outputs the program output as its content.

At `SideContentSampleTab.ts`:
```
////////////////////////
//   React Component  //
////////////////////////

const SideContentSampleTab = (props: any) => {
  const workspaces = useSelector((state: OverallState) => state.workspaces);

  // Require workspace location
  if (!props.workspaceLocation) {
    return <></>;
  }

  const debuggerContext = workspaces[props.workspaceLocation].debuggerContext;

  const replOutput = isEmptyDebuggerContext(debuggerContext)
    ? ''
    : debuggerContext.result.value;

  return (
    <div>
      <p>
        {replOutput}
      </p>
    </div>
  );
};
```
```
////////////////////////
// Spawning Behaviour //
////////////////////////

const toSpawnSampleTab = (debuggerContext: DebuggerContext) => {
  if (debuggerContext.result.value === 'unsample') {
    return false;
  }
  const isToSpawn = isCurrentlyActive('Sample', debuggerContext.workspaceLocation)
    || debuggerContext.result.value === 'sample';
  return isToSpawn;
};
```
```
////////////////////////
//       Package      //
////////////////////////

export const sampleTab: SideContentTab = {
  label: 'Sample',
  iconName: IconNames.ASTERISK,
  body: <SideContentSampleTab />,
  toSpawn: toSpawnSampleTab
};

export default SideContentSampleTab;
```

At `SideContentHelper.ts`:
```
...
const potentialTabs: SideContentTab[] = [sampleTab];
...
```
# Developer Guide

### Data Flow