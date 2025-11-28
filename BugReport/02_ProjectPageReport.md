
## Summary (Summarize the bug encountered concisely)

The label "Create blank project" on the project creatin page contains a typographical error. It displays incorrectly as "Create black project"


## Steps to reproduce     

1. Log in to GitLab, if not already logged
2. Navigate to: https://gitlab.com/projects/new#blank_project
3. Scroll to the project creation options section.
4. Locate the button or text link that should say "Create blank project".
5. Observe the incorrect spelling.

## What is the current bug behavior?

The UI shows incorrect text: "Create black project"
instead of “Create blank project”.  

## What is the expected correct behavior?

The text should be: "Create blank project"
     
## Relevant logs and/or screenshots

No logs available (UI typo). Screenshot added:  
[Image info](../Image/Bug_Project_create_blank.png)

## Possible fixes

Update the UI label in right component. Fix the typo in the frontend template: Replace "Create black project" → "Create blank project".

## Whom do you report/ Assign To/ Tags

Frontend Developer

ui, typo, project-page, frontend

## Priority

Medium - it does not disable service but affects to clarity
      
