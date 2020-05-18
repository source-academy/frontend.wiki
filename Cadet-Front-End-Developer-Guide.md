> This documentation may not be up-to-date. Please help to update if there is any discrepancies.

Cadet Front-End is mainly written in TypeScript, React, Redux, and React-Redux. Do familiarise yourself with the technologies to help understand the application.

All paths here are assumed to be from the root directory.

**CAUTION**: There are multiple interfaces declared in different files with different names, with different requirement. Similarly, there are multiple modules under the same name being exported. 

## 1. Root Directory Structure

| Files             | Description |
|-------------------|-------------|
| `localStorage.ts` | responsible to load and store the state locally within the browser                         |
| `index.ts`        | root of the application, responsible for initialising front-end and connecting to back-end |
| `createStore.ts`  | main [Redux store](https://redux.js.org/api/store) of the application                                                              |

<p></p>

| Directory     | Description |
|---------------|-------------|
| `actions`     | contains action creators, one file per reducer, combined in index                     |
| `assets`      | contains static assets                                                                |
| `components`  | contains all react components                                                         |
| `containers`  | contains Higher Order Component (HOC) that inject react components with Redux state   |
| `mocks`       | contains mock data structures for testing                                             |
| `reducers`    | contains all Redux reducers and their state, combined in index                        |
| `sagas`       | contains all Redux sagas, combined in index                                           |
| `slang`       | contains the source interpreter, js-slang                                             |
| `styles`      | contains all SCSS styles                                                              |
| `terraform`   | ---                                                                                   |
| `typings`     | ---                                                                                   |
| `utils`       | contains utility modules                                                              |


## 2. Front-End Structure [WIP]

Below is the hierarchy of front-end components.

## 3. Store

Initialised at `./createStore.ts`. The middlewares used are [sagaMiddleware](https://redux-saga.js.org/) and routerMiddleware. The same middlewares are used as store enhancers as well.

Automatically saves the store state every 1000 ms.

Related file(s): `./createStore.ts`
> To access the main store, `import { store } from ./createStore`.

## 4. Storage

Only used by the store. Provide `loadStoredState` and `saveState` functionality. All data are stored locally within the browser.

Related file(s): `./localStorage.ts`

## 5. Components

### 5.1. Application
The root component of front-end. It is responsible for tying together every component in front-end or provide a direction to other components, as well as relaying actions from user to the responsible component.

Specifically, it is responsible for:
- Execute user program on playground component
  - Parse source program
  - Parse specified chapter (if any)
  - Parse source language variant (if any)
  - Parse external library used
  - Parse execute time limit specified by user
  - Raise flags to allow responsible components to handle the parsed information
- Direct to academy page. If user is not logged in, direct to login page
- Direct to login page
- Direct to playground page
- Direct to mission control page
- Direct to contributor page
- Direct to material page
- Direct to sourcecast page

|Props|   |
|-----|---|
| accessToken               | optional  |
| currentPlaygroundChapter  | mandatory |
| currentPlaygroundVariant  | mandatory |
| role                      | optional  |
| title                     | mandatory |
| name                      | mandatory |
| currentExternalLibrary    | mandatory |

Related file(s): `./components/Application.tsx`,  `./containers/ApplicationContainers.ts`

### 5.2. Login

Handles authentication fetching and user login.

|Props|   |
|-----|---|
| luminusCode               | optional  |


Related file(s): `./components/Login.tsx`, `./containers/LoginContainers.ts`

### 5.3. Profile

Encapsulate student profile and information, as well as responsible for fetching assessment overview if name and role is specified. Contain Profile Card component. Many of rendered section depends on on their Assessment categories and status.

|Props|   |
|-----|---|
| name                      | optional  |
| role                      | optional  |
| assessmentOverviews       | optional  |

Related file(s): `./components/Profile.tsx`, `./containers/ProfileContainers.ts`

#### 5.3.1. Profile Card

Encapsulate the student's profile, progress, and assessment result.

Related file(s): `./components/dropdown/ProfileCard.tsx`

### 5.4. Academy

The Source Academy. It consists of NavigationBar, Game, and Grading.

By itself, Source Academy is responsible for:
- Fetch notifications
- Parse incoming URL using regex
- Direct pages based on the URL to the correct component
  - /academy/contest &rarr; contest
  - /academy/game &rarr; mission
  - /academy/path &rarr; path
  - /academy/sidequest &rarr; sidequest
  - /academy/practical &rarr; practical
  - /academy/grading &rarr; grading
  - /academy/material &rarr; material upload
  - /academy/sourcereel &rarr; sourcereel
  - /academy &rarr; dynamically redirect to last page. If none, redirect to home page

The links above may not reflect actual links; some links are incorporated with additional information e.g. submission id. This component will automatically parse the additional information and direct the user to the correct page.

|Props|   |
|-----|---|
| historyHelper             | mandatory |

Related file(s): `./containers/academy/index.ts`, `./components/academy/index.ts`

#### 5.4.1. Navigation Bar

Encapsulate necessary information within academy: notifications for each assessment category (mission, sidequest, path, contest, practical), display information of user, as well link to material page.

|Props|   |
|-----|---|
| role                      | mandatory |

Related file(s): `./components/academy/NavigationBar.tsx`

#### 5.4.2. Game [WIP]

Consists of everything that is included in the Source Academy storyline. Saves the last state/canvas of the user as `HTMLCanvasElement`.

Specifically, it includes:
- managers (dialog-manager, external-manager, location-manager, map-manager, object-manager, quest-manager, save-manager, sound-manager, story-manager)
- effects (black-overlay, filter-effects)
- assets (map-overlay)

Majority of assets of the game is stored at [AWS](https://s3-ap-southeast-1.amazonaws.com/source-academy-assets/).

Initialisation is done at `./components/academy/game/index.ts`.

|Props|   |
|-----|---|
| canvas                    | mandatory |
| name                      | mandatory |
| story                     | mandatory |

Related file(s): `./components/academy/game/*`, `./containers/GameContainer.ts`

#### 5.4.3. Grading [WIP]

Encapsulate grading: grading status, marks, exp, editing, submission/unsubmission, and sorting submissions.

Related file(s): `./components/grading/*`, `./containers/academy/grading/GradingEditorContainer.ts`, `./containers/academy/grading/GradingWorkspaceContainer.ts`

##### 5.4.3.1 Grading Editor [WIP]
##### 5.4.3.2 Grading Workspace [WIP]

### 5.5 Assessment

Used by Academy component and Mission Control component. Works together with Assessment Workplace component and Grading Result component. Together, they encapsulate the state of code editor (running/debugging mode, highligh position, etc), state of repl, as well as the grading result of the assessment. 

By itself, it is responsible for acknowledging notifications, fetching assessment overview, and handling submission of assessments. 

Assessments constants are declared at `./components/assessment/assessmentShape.ts`

|Props|   |
|-----|---|
| categoryFilter            | mandatory |
| stateProps                | mandatory |

Related file(s): `./components/assessment/index.ts`, `./containers/assessment/index.ts`

#### 5.5.1 Assessment Workplace

Encapsulate the state code editor during assessment; includes the assessment briefing and resetting code to assessment template. 

As it is dealing with the code editor, it also receives code editor props and receives actions similar to code editor (e.g. chapter selection, context clearing, editor value change, interrupts, repl evaluation and output, debugger state, etc).

|Props|   |
|-----|---|
| assessment                | optional  | 
| autogradingResults        | mandatory |
| editorPrepend             | mandatory |
| editorValue               | mandatory |
| editorPostpend            | mandatory |
| editorTestcases           | mandatory |
| editorHeight              | mandatory |
| editorWidth               | mandatory |
| breakpoints               | mandatory |
| highlightedLines          | mandatory |
| hasUnsavedChanges         | mandatory |
| isRunning                 | mandatory |
| isDebugging               | mandatory |
| enableDebugging           | mandatory |
| newCursorPosition         | optional  |
| output                    | mandatory |
| replValue                 | mandatory |
| sideContentHeight         | optional  |
| storedAssessmentId        | optional  |
| storedQuestionId          | optional  |
| assessmentId              | mandatory |
| questionId                | mandatory |
| notAttemted               | mandatory |
| closeDate                 | mandatory |

Related file(s): `./components/assessment/AssessmentWorkspace.tsx`, `./containers/AssessmentWorkspaceContainer.ts`

#### 5.5.2 Grading Result

Encapsulate the result of assessment.

|Props|   |
|-----|---|
| graderName                | mandatory |
| gradedAt                  | mandatory |
| xp                        | mandatory |
| grade                     | mandatory |
| maxGrade                  | mandatory |
| maxXp                     | mandatory |
| comments                  | optional  |

Related file(s): `./components/assessment/GradingResult.tsx`

### 5.6. Material

Responsible for fetching the material based on the material index.

The styling is done under `./components/material/MaterialTable.tsx`.

Info of material is declared at `./components/material/materialShape.ts`.

|Props|   |
|-----|---|
| materialDirectoryTree     | mandatory |
| materialIndex             | mandatory |

Related file(s): `./components/material/Material.tsx`, `./components/material/MaterialTable.tsx`, `./containers/material/MaterialContainer.ts`

#### 5.6.1. Material Upload

Responsible for creation of material folders, uploading of materials, and deletion of material folder/file.

Handle fetching of material based on index as well.

|Props|   |
|-----|---|
| materialDirectoryTree     | mandatory |
| materialIndex             | mandatory |

Related file(s): `./containers/material/MaterialUploadContainer`

### 5.7. Mission Control

> :exclamation: Exported as `Assessment` module - same name as Assessment component.