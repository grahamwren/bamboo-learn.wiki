# Bamboo Learning Progress Report
WrenGhannamCerasoli
## Abilities by User-Type by Data Model
| User-Type | Model | Ability |
| :------ | :------------- | :------------- |
| Student | User | index
| | | view
| | | edit (only their own)
| | Course | index
| | Enrollment | create (only their own)
| | | delete (only their own)
| | | index (only their own)
| | | view (only their own)
| | Assignment | index (only for classes they are enrolled in)
| | | view (only for classes they are enrolled in)
| | Submission | create (only their own)
| | | index (only their own)
| | | view (only their own)
| Teacher | All | All student abilities
| | User | no additional
| | Course | edit (those for which they are an instructor)
| | Enrollment | create (in courses for which they are an instructor)
| | |  delete (in courses for which they are an instructor)
| | Assignment |  create (in courses for which they are an instructor)
| | | edit (in courses for which they are an instructor)
| | | delete (in courses for which they are an instructor)
| | Submission | index (in courses for which they are an instructor)
| | | view (in courses for which they are an instructor)
| Admin | All | All teacher abilities
| | User | create (all)
| | | edit (all)
| | | delete (all)
| | Course | create (all)
| | | edit (all)
| | | delete (all)
| | Enrollment | create (all)
| | | delete (all)
| | Assignment | no additional actions
| | Submission | no additional actions
