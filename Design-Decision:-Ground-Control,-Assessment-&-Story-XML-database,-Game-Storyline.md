21/5 discussion - Prof Henz, Hao Wei & Jet

Related Issues: [source-academy/cadet-frontend#1131](https://github.com/source-academy/cadet-frontend/issues/1131) , [source-academy/cadet#592](https://github.com/source-academy/cadet/issues/592)

# Ground Control
1. The one-stop portal to upload, publish, delete and modify Assessment & Story XMLs
2. XMLs are identified by a unique ID (string)
3. Attributes that can be edited via ground control (ID, open/close dates, category etc.) overrides their corresponding attribute values specified in the XML content
4. Staff can define the system time & user state (story progress) by submitting a Game State JSON, the frontend will change the Assessment & Story XML availability according to the user state

# XML database
1. All published/unpublished Assessment & Story XMLs are hosted in the same PostgreSQL bucket
2. If a user is logged in as a Student, only published XMLs can be queried
3. If a user is logged in as a Staff, all published & unpublished XMLs can be queried
4. The ID (string) of an XML file must be unique

# Game Storyline
1. Each Story XML has its own open & close date
2. The progress of a Story XML is independent of its attached mission's (Assessment) completion progress or release date
3. The priority of playing available Story XMLs is its open date, followed by ID (tie breaker)
4. A Story XML will always be played, unless (1) the system time is before open time or after close time, or (2) the Story XML has been played before
5. Potential story mode: A mission (Assessment) has several tasks and each task has an introductory Story. The story writer can create multiple Story XMLs for the mission and create an intertwined experience of progressing in the story and completing the mission tasks.
6. A Story that is unrelated to any of the Assessment can also exists due to 2.
7. If no story is available (either all close dates has elapsed or all stories has been played), the game plays the background (dependencies) Story XML

# Assessment Tabs
1. The frontend can switch from the playground to game after submitting a task, to continue the storyline, if the Story XML requested such action