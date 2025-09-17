Implement a Web application for customisable forms (quizzes, tests, questionnaires, polls, etc.). Something similar to Google Forms. Users define "templates" (the set of questions, their names and descriptions, etc.), and other users fill out "forms" (their specific answers) using these templates (e.g., enter or select values in the fields). E.g., I create a template with one integer-valued question "How many apples do you eat per day?" Users fill out corresponding forms, and I can analyse the answers.
Each template in the table is a link to the template page that contains several tabs:
general settings like title, description, etc. (see below) as well as access settings (all authenticated users for "public" templates or specified user only for "restricted"),
editable set of questions,
"results", i.e. all filled-out forms based on the given template (with the links to the forms, of course),
aggregation of the results/answers (e.g., average value for a numeric field, most often answer for a string field, etc.).
Settings of the template are the following:
title,
description (with markdown formatting support),
topic (one value from the predefined list, for example, "Education," "Quiz," and, of course, "Other"—new values to this list are added through the database; there is no need for the UI),
optional image/illustration (uploaded by the users into the cloud),
tags (the user can enter several tags; it’s necessary to support autocompletion—when the user starts text entering, you have to display a dropdown with tags starting with the entered letter already stored in the database).
