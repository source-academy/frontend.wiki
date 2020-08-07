Dynamic Module aims to enhance Side Content flexibility and capabilities, as well as to make each Side Content Tab to be able to load dynamically based on the program ran.

The __spawning__ and __despawning__ of module tab will be triggered whenever a program is evaluated, regardless whether it is from the REPL or the Editor.

Dynamic Module consists of two components:
1. React Component for front end
2. Module library, at the [modules](https://github.com/source-academy/modules) repo

A Module creator can implement just the library if there is no need for any visualisation on front-end, or just the React component if there is no need for any additional module library. Of course, implementing both React Component and Module library is also possible.

# User Guide/Module Creator Guide

### 1. Creating a New Module

Side Content accept `SideContentTab` (defined at `src/commons/sideContent/SideContentTypes`). As such, the module tab must be packaged into this `SideContentTab` for it to be integrated into Side Content.

1. Create a new `.ts` file, prepend the name file with `SideContent` and save it under `src/commons/sideContent/`.
2. Create a (preferably functional) React component.
3. Create a separate function that specify when to spawn the module OUTSIDE the React component, following the signature `(debuggerContext: DebuggerContext) => boolean`.
4. Wrap the React component into type of `SideContentTab`, and is ready to be integrated.
---
### 2. Accessing Data

> ❕ Any call to the backend (e.g. from [modules](https://github.com/source-academy/modules) repo, or anywhere else) must be handled by the module creator themselves.

The information of the raw code, external libraries used, context (among other things) are packaged into `debuggerContext` and stored at the application store, specifically at `state.workspaces.<YOUR CURRENT WORKSPACE LOCATION>.debuggerContext`, e.g. `state.workspaces.playground.debuggerContext`.

The most up-to-date definition of `debuggerContext` is defined at `src/commons/workspace/WorkspaceTypes.ts`.

```typescript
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

```typescript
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
---
### 3. Integration into Source Academy

1. Open `src/commons/sideContent/SideContentHelper.ts`.
2. Import your `SideContentTab`, e.g. `yourOwnTab: SideContentTab` and include it into the array `potentialTabs`.
> e.g. `potentialTabs = [sampleTab, yourOwnTab]`.
---
### 4. Module Tab Template

We provide sample code as a template. Below, the module tab is spawned when program output is `sample`, and despawned when program output is `unsample`. It simply outputs the program output as its content.

At `SideContentSampleTab.ts`:
```typescript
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
```typescript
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
```typescript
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
```typescript
...
const potentialTabs: SideContentTab[] = [sampleTab];
...
```
# Developer Guide

### 1. Data Flow

The `debuggerContext` is collected from SagaMiddleware, specifically at `WorkspaceSaga` during evaluation of any code. After evaluation of any code, we dispatch an action loaded with `debuggerContext`. The corresponding reducer, `WorkspaceReducer`, saves the `debuggerContext` into the store.

---
### 2. Previous Architecture Data Flow Problem and Solution

Previously, there is almost no information passed by front end to the module tabs. In other words, module tabs and the module back end do not have direct access to the program being run. 

```
 ---> = data flow
 ---+ = child component (no data flow)               
                                    
program ---> sagas ---> front-end ---+ module front end
```
In the event that the module tab require additional information, they have to invent a way to collect the information and pass it to their corresponding module tab. This introduces many 'inventive' ways throughout the code base for their data collection. 

```
 ---> = data flow
 ---+ = child component (no data flow)
       
                      _______________________
                     |                       |  'inventive' collection of data from sagas
                     |                       v               
program ---> sagas ---> front-end ---+ module front end
```

As such, the solution is to introduce a formalised pipeline such that module tabs are able to easily access their required information. The front-end now saves the required data and save it into the store, where module tabs can easily access the required information. This eliminate the need for other 'inventive' ways to be deployed and clutter the code base.

```
 ---> = data flow
 ---+ = child component (no data flow)

                                 ------> store     
                                 |         |               
program ---> sagas ---> front-end          | fetch required data from store, just like any React Component
                                 |         v
                                 ---+ module front end
```
---
### 3. Triggering the spawning and despawning of Module Tabs

On every program run, the `debuggerContext` will be updated automatically. Side Content will be notified as it is subscribed to `debuggerContext` and will prompt all of the potential module tabs with the new information. All potential module tabs that wants to spawn will be added into tabs to be rendered.

---
### 4. Passing `workspaceLocation` as a props

We pass the `workSpaceLocation` as props into the module tab by directly modifying the JSX element (`body` attribute in `SideContentTab`).

```typescript
const tabBody: JSX.Element = workspaceLocation
  ? {
      ...tab.body,
      props: {
        ...tab.body.props,
        workspaceLocation
      }
    }
  : tab.body;
```

### 5. Future Improvement

Passing the body as JSX element is a bad practice which makes it difficult to pass in props. Unfortunately, this is the current adopted way of Side Content, and Dynamic Module simply extends the bad practice. This should be changed in the future to not pass a JSX element.
