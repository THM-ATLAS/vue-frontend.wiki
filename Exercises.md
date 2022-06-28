# Purpose

One of the core features of ATLAS is it's exercises. An Exercise has a title, formatted exercise text (using Markdown), and optionally tags. It belongs to one specific module, and can be accessed through the module's page. 

# Exercises

Located at `/{moduleID}/e/{exerciseID}` with `moduleID` being the ID assigned to one specific module and `exerciseID` being the ID assigned to one specific exercise.

This is the page for users to look at an exercise. In addition, the buttons to visit all the pages related to submissions can be found here: `My solution` and `View submissions`.

## Edit or delete an Exercise

Located at `/{moduleID}/e/{exerciseID}/edit`

Here, teachers can edit the title, description and tags of an exercise, as well as delete the exercise. The user can choose from a list of tags or create new ones.
To edit the content of the exercise itself, the page provides a markdown editor with live preview. It currently features:
- formatting text
- image upload
- tables, lists and diagrams
- mathematics and code


# Submissions

Users can submit solutions to exercises, which will either be evaluated automatically or manually by a lecturer, depending on the type of exercise. ATLAS currently provides the type text-field; multiple choice and code will follow soon. 

An evaluation includes a score in percent, as well as an optional comment from the lecturer to provide feedback.

## Submit and view a solution and it's evaluation

Located at `/{moduleID}/s/{exerciseID}`

Depending on whether the user has submitted a solution to the specific exercise yet, they can...
- submit a solution
- view their submitted solution, as well as the evaluation status and other useful information regarding their submission (submissionID, date and submission type)

The evaluation status is either pending, if no lecturer has evaluated the submission yet, or evaluated. An evaluation includes a score in percent, the lecturer's name, as well as an optional comment giving feedback.

In addition, the page provides a button for the user to navigate to the page, where they can edit or delete their submission.

## Edit and delete a submission

Located at `/{moduleID}/s/{exerciseID}/edit/{submissionID}` with `submissionID` being the ID associated with the submission to be edited or deleted

Here, the user can edit the content of their submission or delete it.

## View all submissions to an exercise

Located at `/{moduleID}/eval/{exerciseID}`

This is the page for tutors and teachers of a module to manage the evaluations to all the submissions to a specific exercise.
It provides a table for an overview over all the submissions and their status. The table includes...
- the submission's ID
- the user's ID
- submission type
- date
- status (evaluated or pending)
- a button to view the submission and add, view or manage it's evaluation

## Evaluate a submission

Located at `/{moduleID}/eval/{exerciseID}/{submissionID}` with `submissionID` being the ID associated with the submission to evaluate

This page provides a table with useful information regarding the submission, the solution itself, as well as a score slider and a text field for an optional comment. The user can either add an evaluation, edit the current one or delete it.