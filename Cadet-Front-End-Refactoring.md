> This page reflects ongoing efforts in refactoring Cadet Front-End for better maintainability and scalability. As such, the page may not be up-to-date. Simultaneously, we will remove archived projects from the code base to maintain succinctness. 

## Refactor Phases

Refactoring of Cadet Front-End will be done in phases:
1. Achieving directory structure with minimum changes to the code 
2. Progressively transfer usage from unrefactored to refactored structure 
3. Decide coding standards 
4. Refactoring of actual code to achieve feature structure (including /actions/ and /reducers/) _**[current phase]**_
5. Apply coding standards
6. Remove legacy codes / archived features
7. Transfer tests

Between each step, the SA will be tested for safety and stability.

## Archived Features

Related code will be removed from the code base.

- Announcement
- Material
- Chat

-----

## 1. Directory Structure

The following directory structure is proposed:

```
archives/
commons/
  commonFeatures1/
  commonFeatures2/
features/
  feature1/
    feature1Action.ts
    feature1Epics.ts
    feature1Reducer.ts
    feature1Selector.ts
    feature1Types.ts
    feature1Helper.ts
  feature2/
pages/
  page1/
    subcomponents/
    page1Component.tsx
    page2Container.ts
  page2/
    page2_1/
    page2_2/
```

The root directory contains 3 directories:

| Directories | Description | Example |
|-------------|-------------|---------|
| archives    | legacy features that are no longer maintained or used | Chat
| commons     | common components found in several pages, eg Editor, REPL, Buttons etc | controlButton
| features    | features in the project. To be as modular as possible. Contain reducers, actions, utils, sagas, epics/services, helpers. Usually, has corresponding component under pages/ directory.   | Material, Profile
| pages       | represent the pages (URL) of the project. Contains the component and containers of the page while subcomponents/ store smaller/exclusive components used by the page. Other than subcomponents/, any directory under it must be a subpage of the page.  | /academy, /playground


We also provide example directories structure in Source Academy context:

```
commons/
  workspace/
  editor/
features/
  grading/
pages/
  academy/
    dashboard/        <-- /academy/dashboard/ page
    grading/          <-- /academy/grading/ page
    subcomponents/    <-- store mini components only used by /academy/
  playground/
```

The objective of the directory structure change is to allow easy addition/removal of features. Under this structure, addition of features are as follows:
1. Add the desired feature directory under `feature/` directory
2. Add a new page directory under `pages/` directory AND/OR modify existing pages component and container 

Similarly, removal of features are as follows:
1. Remove the desired feature directory under `feature/` directory
2. Delete AND/OR modify existing pages component container

## 2. Feature and Page Structure

### 2.1. Feature Structure

We propose the following structure within the feature directory:

```
feature1/
   feature1Action.ts
   feature1Epics.ts
   feature1Reducer.ts
   feature1Selector.ts
   feature1Types.ts
   feature1Helper.ts
```

Each feature should be as modular as possible i.e. able to function properly on its own as much as possible. Not all components require all the files; some may not need selector or epics for example.

#### 2.1.1 FeatureAction 

Contains the action related to the feature.

#### 2.1.2 FeatureEpics [WIP]

#### 2.1.3. FeatureReducer 

Contains the reducers related to the feature.

#### 2.1.4. FeatureSelector [WIP]

#### 2.1.5. FeatureTypes

Contains enums, types, and constants to be used by the component.

#### 2.1.6. FeatureHelper

Contains helper functions used by the component.

### 2.2. Page Structure

We propose the following structure within the page directory:

```
/pages/page1
  /subcomponent
   - page1SubAComponent.tsx 
   - page1SubAContainer.ts
   - page1SubBComponent.tsx <-- small subcomponent that does not have a container
- page1Component.tsx
- page1Container.ts
```

#### 2.2.1. Subcomponent

Stores any small components that are exclusively used by the parent page. If the subcomponent is shared across pages, then commons/ is a better directory to store the subcomponent.

## 3. Special Case: Tightly Coupled Components with Shared Variables/Constants

We allow modification to the feature structure in the event that there are multiple components which are tightly coupled, have similar purpose, and share variables or constants to avoid code duplicity. In such event, the components should be grouped under the same feature directory i.e. parented by the same directory. Shared files can be put in the parent directory.

Please refer to `feature/material` as an example, where it consists of 3 individual components with shared Reducer and Types.

```
feature/
  material/              <- parent directory
    materialFetch/
    materialTable/
    materialUpload/
    materialReducer.ts   <- shared reducer
    materialTypes.ts     <- shared types
```

## 4. Coding Standards

### 4.1. Class and Function Comments

Above each class definition, it is required to have comments on what is the class purpose within the application. The only class exempted from class comments are self-explanatory class (short class, ~<50 LoC). Additionally, state its requirements/dependencies (if any). Below is an example of class comment.

```
/**
 * This is an example of class comment.
 * The class fetches the assessment of students.
 */
class SampleClass extends React.Component<...> { ... };
```

Above each high-complexity function definition, it is required to have comments on what is the purpose of the function. The only functions exempted from function comments are self-explanatory functions (short function, ~<10 LoC). Additionally, state its requirements/dependencies (if any). Below is an example of function comment. 

```
/**
 * This is an example of function comment. 
 * The function serves the purpose of: ...
 */
const sampleFunction = () => { ... };
```

Other than class and function comments, all other comments must use the single-line comments (`\\`). Good code should be self-explanatory and not need much comments to begin with. Hence, if you find yourself writing many comments, consider refactoring the code for clarity.

### 4.2. Class Template

#### 4.2.1 Class Initialisation Template

We declare the attributes within a type `State` outside the class, in which will be used as part of the React.Component.

```
type State = {
   a: ... ;
   b: ... ;
};

class Example extends React.Component<..., State> {
  constructor() {
    this.state = {
      a = ...
      b = ...
    };
  }
}
```
#### 4.2.2. Order of Class Methods

Within the class, the methods should be ordered as: 1. Constructor, 2. Handlers, 3. Helpers, 4. componentDidMount (if applicable), and 5. render (if applicable)

```
class EgExample extends ... = () => {
  constructor()
  handlerEventA()
  ...
  handlerEventZ() 
  helperMethodA()
  ...
  helperMethodZ()
  componentDidMount()
  render()
}
```

### 4.3. Import Statements

Between import statements, the import statements must be ordered alphabetically based on its import path. Within a group import, the modules must be sorted alphabetically.

```
import {
  aaa,
  bbb,
  ccc,
  sss
} from ...; <-- Modules are ordered alphabetically within group imports

import zComponent from 'aaa/component'
import aComponent from 'zzz/component' <-- Alphabetical order based on import path
```

### 4.4. `<``>` Format

Prefer one line format:

```
const EgExample extends React.Component<DispatchProps, {}> = () => { 
 ...
}
```

Compared to:
```
const EgExample extends React.Component<
  DispatchProps, {}
> = () => { 
 ...
}
```

### 4.5. Interface vs Types

Unless absolutely needed, prefer Types to Interface.

```
type ComponentProps = DispatchProps & OwnProps & StateProps;
type DispatchProps = { ... };
type OwnProps = { ... };
type StateProps = { ... };
```

### 4.6. Do NOT Export Nameless Functions or Modules

Always export functions or modules under a unique name. We provide the following example:

```
const ExampleContainer = withRouter<IPropType>(
  connect(
    mapStateToProps,
    mapDispatchToProps
  )(Example)
);

export default ExampleContainer;
```

Similarly when importing the module, do not rename the module as much as possible. We have seen the horror of programmer naming ability, and do not wish to perpetuate it. The following is an example of what should NOT been done:

```
import IWantToBeSpecialSoIRenameTheComponent from './ControlButton'
```

### 4.7. Usage of `index.ts`

We do NOT welcome usage of `index.ts` in this project. While it has its uses under conventional practice, it has inflicted more confusion than benefits under this project.

`index.ts`, under this project, will specifically refer to the root page.

### 4.8. DispatchProps, StateProps, OwnProps

The three props must be defined at its component file i.e. `...Component.tsx`. Do not rename it to anything else. The combination of the three props, must be named as <ClassName>Props.

```
type WorkspaceProps = DispatchProps & StateProps & OwnProps;
type DispatchProps = { ... };
type StateProps = { ... };
type OwnProps = { ... };
```

## 5. Dependencies between Components

This section is to track the dependencies between major components. 

If the major component is further broken down to sub-components but only exclusively used by the aforementioned, it is not listed here.
> e.g. MaterialTable depends on DeleteCell and DownloadCell components. However, DeleteCell and DownloadCell are only exclusively used by MaterialTable (hence stored under `materialTable/` directory); thus will not be listed here.

### 5.1. Material

Consist of MaterialFetch, MaterialTable, MaterialUpload. 

- MaterialFetch depends on MaterialTable
- MaterialUpload depends on MaterialTable
- MaterialTable depends on commons/ControlButton

### 5.2. Profile

- Profile depends on Assessment
- ProfileCard depends on Assessment

### 5.3. Assessment

- Assessment depends on AssessmentWorkspace
- Assessment depends on NotificationBadge (❕ cyclic dependency)
- Assessment depends on commons/ControlButton
- Assessment depends on commons/ContentDisplay
- Assessment depends on commons/Markdown

### 5.4. AssessmentWorkspace

- AssessmentWorkspace depends on Workspace
- AssessmentWorkspace depends on ControlBar
- AssessmentWorkspace depends on sideContent
- AssessmentWorkspace depends on sideContent/Autograder
- AssessmentWorkspace depends on sideContent/ToneMatrix
- AssessmentWorkspace depends on Editor

### 5.5. NotificationBadge

- NotificationBadge depends on Assessment (❕ cyclic dependency)

### 5.6. Dropdown

- Dropdown depends on Profile

### 5.7. Workspace

- Workspace depends on MCQChooser
- Workspace depends on Editor
- Workspace depends on SideContent
- Workspace depends on Repl
- Workspace depends on ControlBar

### 5.8. Repl

- Repl depends on sideContent/CanvasOutput

### 5.9. MCQChooser

- MCQChooser depends on Assessment
- MCQChooser depends on commons/Markdown

### 5.10. Editor

- Editor depends on CollabEditing

### 5.11. CollabEditing

- No dependencies on other components

### 5.12. SideContent

Consist of Autograder, AutograderCard, CanvasOutput, EnvVisualiser, FaceapiDisplay, Inspector, ListVisualizer, ResultCard, SubstVisualizer, ToneMatrix, VideoDisplay, and SideContentComponent itself.

- Autograder depends on Assessment
- Autograder depends on commons/ControlButton
- Autograder depends on sideContent/AutograderCard
- Autograder depends on sideContent/ResultCard
- AutograderCard depends on Assessment
- AutograderCard depends on sideContent/CanvasOutput
- ResultCard depends on Assessment
- SubstVisualiser depends on commons/ControlButton

### 5.13. ControlBar

Consist of AutorunButton, ChapterSelect, ClearButton, EvalButton, ExecutionTime, ExternalLibrarySelect, NextButton, PreviousButton, QuestionView, ResetButton, ReturnToAcademyButton, RunButton, SaveButton, SessionButton, ShareButton, ToggleEditModeButton, and ControlBarComponent itself.

- AutorunButton depends on commons/ControlButton
- AutorunButton depends on ControlBar/RunButton
- ClearButton depends on commons/ControlButton
- EvalButton depends on commons/ControlButton
- ExternalLibrarySelect depends on Assessment
- NextButton depends on commons/ControlButton
- NextButton depends on ControlBar/ReturnToAcademyButton
- PreviousButton depends on commons/ControlButton
- QuestionView depends on commons/ControlButton
- ResetButton depends on commons/ControlButton
- ReturnToAcademyButton depends on commons/ControlButton
- RunButton depends on commons/ControlButton
- SaveButton depends on commons/ControlButton
- SessionButton depends on commons/ControlButton
- SessionButton depends on CollabEditing
- ShareButton depends on commons/ControlButton
- ToggleEditModeButton depends on commons/ControlButton

### 5.14. XMLParser

> ❕  Previously named XMLParse. Renamed to XMLParser to follow noun convention.

- XMLParser depends on Assessment

### 5.15. MissionCreator

> ❕  Previously named ImportFromFileComponent. Why does it use verb? Why the appended 'Component'? Renamed to MissionCreator to better reflect its role.

- MissionCreator depends on commons/ControlButton
- MissionCreator depends on Assessment
- MissionCreator depends on XMLParser

### 5.16. EditingWorkspace

> ❗ Previously mistakenly exported as AssessmentWorkspace. No one knows why. Renamed into EditingWorkspace to match the feature name.

- EditingWorkspace depends on Assessment
- EditingWorkspace depends on commons/ControlButton
- EditingWorkspace depends on commons/Markdown
- EditingWorkspace depends on Workspace
- EditingWorkspace depends on ControlBar
- EditingWorkspace depends on Editor
- EditingWorkspace depends on sideContent
- EditingWorkspace depends on sideContent/ToneMatrix
- EditingWorkspace depends on EditingSideContent
- EditingWorkspace depends on XMLParser

### 5.17. EditingOverviewCard

- EditingOverviewCard depends on Assessment
- EditingOverviewCard depends on commons/ControlButton
- EditingOverviewCard depends on commons/Markdown
- EditingOverviewCard depends on XMLParser

### 5.18. EditingSideContent

Consist of AutograderTab, DeploymentTab, GradingTab, ManageQuestionTab, MCQQuestionTemplateTab, ProgrammingQuestionTemplateTab, and TextAreaContent.

- AutograderTab depends on Assessment
- AutograderTab depends on commons/ControlButton
- AutograderTab depends on TextAreaContent
- DeploymentTab depends on Assessment
- DeploymentTab depends on commons/ControlButton
- DeploymentTab depends on TextAreaContent
- GradingTab depends on Assessment
- GradingTab depends on TextAreaContent
- ManageQuestionTab depends on Assessment
- ManageQuestionTab depends on commons/ControlButton
- MCQQuestionTemplateTab depends on Assessment
- MCQQuestionTemplateTab depends on commons/ControlButton
- MCQQuestionTemplateTab depends on TextAreaContent
- ProgrammingQuestionTemplateTab depends on Assessment
- ProgrammingQuestionTemplateTab depends on commons/ControlButton
- TextAreaContent depends on Assessment
- TextAreaContent depends on commons/Markdown

### 5.19 NavigationBar 

- NavigationBar depends on Dropdown

## 6. Dependencies between Pages

This section is to track the dependencies between pages (if any), as well as its components.

### 6.1. Login

- Login does not depend on any page and component.

### 6.2. Contributor

- Contributor does not depend on any page and component.

### 6.3. Dashboard

- Dashboard depends on commons/ContentDisplay
- Dashboard depends on Academy/Grading

### 6.4. MissionControl

> ❗ Previously mistakenly exported as Assessment. No one knows why. Renamed into MissionControl to match the feature name.

- MissionControl depends on Assessment
- MissionControl depends on commons/ContentDisplay
- MIssionControl depends on EditingWorkspace
- MissionControl depends on MissionCreator (previously ImportFromFileComponent)
- MissionControl depends on XMLParser

### 6.5. Academy

Also contain AcademyNavigationBar component.

- AcademyNavigationBar depends on Assessment
- AcademyNavigationBar depends on NotificationBadge
- AcademyNavigationBar depends on DefaultChapter
- Academy depends on Academy/Grading
- Academy depends on Assessment
- Academy depends on Dashboard
- Academy depends on Academy/Game-Dev/StoryUpload
- Academy depends on Academy/Game
- Academy depends on GroundControl
- Academy depends on MaterialUpload
- Academy depends on Sourcereel

### 6.5.1. Grading

Consists of EditGradingCell, GradeCell, GradingStatusCell, UnsubmitCell, and XPCell, GradingWorkspace, and GradingEditor

- EditGradingCell depends on commons/ControlButton
- GradingStatusCell depends on Assessment
- UnsubmitCell depends on commons/ControlButton
- XPCell depends on commons/ControlButton
- GradingWorkspace depends on Assessment
- GradingWorkspace depends on Markdown
- GradingWorkspace depends on ControlBar
- GradingWorkspace depends on Autograder
- GradingWorkspace depends on ToneMatrix
- GradingWorkspace depends on SideContent
- GradingWorkspace depends on Editor
- GradingEditor depends on Markdown
- GradingEditor depends on NotificationBadge
- GradingEditor depends on commons/ControlButton

### 6.5.2. Sourcereel

Contains SourcereelControlbar.

- Sourcereel depends on Sourcecast
- Sourcereel depends on Assessment
- Sourcereel depends on Workspace
- Sourcereel depends on ControlBar
- Sourcereel depends on SideContent
- Sourcereel depends on SideContent/EnvVisualizer
- Sourcereel depends on SideContent/Inspector
- Sourcereel depends on SideContent/ListVisualizer
- Sourcereel depends on SourcecastEditor
- Sourcereel depends on SourcecastTable
- SourcereelControlBar depends on commons/ControlButton

### 6.6 NotFound

- NotFound does not depend on any page and component.

### 6.7. Playground

- Playground depends on Assessment
- Playground depends on commons/Markdown
- Playground depends on Workspace
- Playground depends on ControlBar
- Playground depends on Editor
- Playground depends on SideContent
- Playground depends on SideContent/EnvVisualizer
- Playground depends on SideContent/FaceapiDisplay
- Playground depends on SideContent/Inspector
- Playground depends on SideContent/ListVisualizer
- Playground depends on SideContent/SubstVisualizer
- Playground depends on SideContent/VideoDisplay

### 6.8. Sourcecast

Contains SourcecastControlBar.

- Sourcecast depends on Assessment
- Sourcecast depends on ControlBar
- Sourcecast depends on SideContent
- Sourcecast depends on SideContent/EnvVisualizer
- Sourcecast depends on SideContent/Inspector
- Sourcecast depends on SideContent/ListVisualizer
- SourcecastSelectCell depends on commons/ControlButton
- SourcecastDeleteCell depends on commons/ControlButton
- SourcecastControlBar depends on commons/ControlButton

### 6.9. Application

- Application depends on GameDev
- Application depends on Game
- Application depends on GroundControl
- Application depends on Sourcereel
- Application depends on Grading
- Application depends on Dashboard
- Application depends on Assessment
- Application depends on MaterialUploadContainer
- Application depends on Academy