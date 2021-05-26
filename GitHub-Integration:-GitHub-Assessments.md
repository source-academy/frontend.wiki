This page is WIP  

## Introduction
GitHub Assessments will be a lightweight replacement for the current assessments that does not require a backend to maintain.
Instructors can make use of Source Academy and GitHub Classroom to post, receive and mark student assignments.
This is achieved through the use of GitHub API to recognize and pull Source Academy relevant repositories and allowing the user to answer questions through the front-end.

## Users
- Instructors
- Students

## For Instructors

### Creating an assessment on GitHub Classroom

acceptLink is generated on GitHub Classroom right after creating an assignment.

repoPrefix is needed for SourceAcademy to identify the repositories in the organization.
Click on Edit assignment and fill in Custom repository prefix.

Formatting for .CourseInformation.json:
```
{
  "CourseName": "CS1101S",
  "assessmentCategories":
  [
    {
      "categoryDisplayName": "Mission",
      "assessments":
      [
        {
          "id": "M6A_v07",
          "title": "Curve Introduction",
          "openAt": "2020-01-01T-00:00+00",
          "closeAt": "2021-12-31T-23:59+00",
          "published": "yes",
          "coverImage": "https://imgur.com/r/cats/MHXp1kt",
          "shortSummary": "In this mission, you get introduced to visible functions, called Curves!",
          "acceptLink": "https://classroom.github.com/a/PyAUhdfe",
          "repoPrefix": "sa-mission-curves"
        },
        {
          "id": "M6B",
          "title": "Sorting Things Out",
          "openAt": "2020-01-01T-00:00+00",
          "closeAt": "2021-12-31T-23:59+00",
          "published": "no",
          "coverImage": "",
          "shortSummary": "Quicksort assignment description!",
          "acceptLink": "",
          "repoPrefix": "sa-mission-quicksort"
        }
      ]
    },
    {
      "categoryDisplayName": "Quest",
      "assessments":
      [
        {
          "id": "P6_v03",
          "title": "Curves",
          "openAt": "2020-01-01T-00:00+00",
          "closeAt": "2021-12-31T-23:59+00",
          "published": "no",
          "coverImage": "",
          "shortSummary": "The Path P6 covers Lecture L6 of SICP1101 Unit 1.",
          "acceptLink": "",
          "repoPrefix": "sa-quest-curves"
        }
      ]
    },
    {
      "categoryDisplayName":"Paths",
      "assessments":[]
    },
    {
      "categoryDisplayName":"Contests",
      "assessments":[]
    },
    {
      "categoryDisplayName":"Others",
      "assessments":[]
    }
  ]
}
```

Folder structure for course repositories:  
```
RootFolder/
  .CourseInformation.json
```

Folder structure for assessment repositories:  
```
RootFolder/
  Q1/
    Problem.md
    SavedCode.js
    StarterCode.js
  Q2/
    Problem.md
    SavedCode.js
    StarterCode.js
  Q3/
    Problem.md
    SavedCode.js
    StarterCode.js
  LICENSE
  README.md
```

## For Students