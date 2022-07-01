# Purpose

One of the core features of ATLAS is its exercises. An exercise has a title, a formatted exercise text (using [Markdown](https://www.markdownguide.org/basic-syntax/)) and, optionally, tags. It belongs to one specific module (aka. course) and can be accessed through the module's page. 

# Exercises

Located at `/{moduleID}/e/{exerciseID}` with `moduleID` being the ID assigned to one specific module and `exerciseID` being the ID assigned to one specific exercise.

This is the page for users to look at an exercise. In addition, the buttons to visit all the pages related to submissions can be found here: `My solution` and `View submissions`.

## Edit or delete an exercise

Located at `/{moduleID}/e/{exerciseID}/edit`

Here, [teachers](https://github.com/THM-ATLAS/spring-backend/wiki/Rollen#teacher-id--2) can edit the title, description and tags of an exercise, as well as delete the exercise. The user can choose from a list of tags or create new ones.
To edit the content of the exercise itself, the page provides a Markdown editor with live preview. It currently features:
- formatting text
- image upload
- tables, lists and diagrams
- formulars and code


# Submissions

Users can submit solutions to exercises and receive evaluations. These will either be generated automatically or manually by a lecturer (teacher / tutor), depending on the type of exercise. ATLAS currently provides the type `text-field`; `multiple choice` and `code` will follow soon. 

## Submit and view a solution and its evaluation

Located at `/{moduleID}/s/{exerciseID}`

Depending on whether the user has submitted a solution to the specific exercise yet, they can
- submit a solution
- view their submitted solution, along with the evaluation status and other useful information regarding their submission (submissionID, date and submission type)

The evaluation status is either `pending`, if no lecturer has evaluated the submission yet, or `evaluated`. An evaluation includes a score in percent, the lecturer's name, as well as an optional comment giving feedback.

In addition, the page provides a button for the user to navigate to the page where they can edit or delete their submission.

## Edit or delete a submission

Located at `/{moduleID}/s/{exerciseID}/edit/{submissionID}` with `submissionID` being the ID associated with the submission to be edited or deleted

Here, the user can edit the content of their submission or delete it.

## View all submissions to an exercise

Located at `/{moduleID}/eval/{exerciseID}`

This is the page for lecturers of a module to manage the evaluations to all the submissions for a specific exercise.
It provides an overview table of all the submissions and their status. The table includes
- submission ID
- user ID
- submission type
- date
- status (evaluated or pending)
- a button to view the submission and add, view or manage its evaluation

## Evaluate a submission

Located at `/{moduleID}/eval/{exerciseID}/{submissionID}` with `submissionID` being the ID associated with the submission to evaluate

This page provides a table with useful information regarding the submission, the solution itself, as well as a score slider and a text field for an optional comment. Lecturers can either add an evaluation, edit the current one or delete it.