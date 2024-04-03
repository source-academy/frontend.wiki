# Ground Control Configuration Panel

***
## Overview
Ground Control Configuration is a new, user-friendly panel that allows the teaching admin to more easily control their contests/assessments. It enables administrators to toggle token counters, export contest leaderboards, assign entries for voting and customise team assessments when necessary. Future developers working on assessments will benefit from a readily available panel for assessment-related controls and features.

## Main Features

### Feature 1: Token Counter (Completed)
Rationale: Enable administrators to enable token counters which are displayed upon running code. This allows students to easily check their token counts during contests without having to wrap their submissions in the count_tokens function.

Pull Requests
* FE: [Create Token Counter Displayer](https://github.com/source-academy/frontend/pull/2775)
* BE: [Add hasTokenCounter Attribute](https://github.com/source-academy/backend/commit/18a71d366552ee36cdd58b9eff829a4bddc011c4)

Changelog
* Added `hasTokenCounter` to `AssessmentConfiguration` type in frontend
* Added `hasTokenCounter` to `assessment_config` in backend
* Added `hasTokenCounter`, `tokenCount`, and `customNotification` to workspace properties
* Added new `ENABLE_TOKEN_COUNTER` and `DISABLE_TOKEN_COUNTER` action in WorkspaceSaga
* Imported Acorn package to count tokens in the frontend
* Added Repl output type named `NOTIFICATION_OUTPUT` with bright style to differentiate it from normal output
* Added boolean cell in assessment configuration panel to toggle token counter
* Added `max_team_size` to `Assessment` type

Outstanding issues
* `customNotification` can be used to create `NOTIFICATION_OUTPUT` with custom strings, but is currently unused.

***