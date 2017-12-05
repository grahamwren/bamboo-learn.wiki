# Bamboo Learning Progress Report
WrenGhannamCerasoli

## Abstract
Our data model for this project will be an educational institution.

Our application will be responsible for managing student and class information for a school, similar to existing examples. It will support course enrollment, assignment submission and grading, and  user information. Using a log of changes or a similar solution, updates to a course will produce notifications to the instructors and students associated with said course.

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
| | | edit (only to assign a grade, in courses for which they are an instructor)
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

## ER Diagram
MWB File: [here](https://github.com/grahamwren/bamboo-learn/wiki/ERDiagramMVP.mwb)

![ERDiagram](ERDiagramMVP.png)

## Technical Specifications
Code: [GitHub](https://github.com/grahamwren/bamboo-learn)

Website: [Bamboo Learn](https://bamboo-learn.herokuapp.com)

Language: Ruby@2.4.4

Web Framework: Rails@5.1.4
- Database Adapter: ActiveRecord@5.1.4
- Login Management: Devise@4.3.0
- Package Management:
  - Bundler@1.16.0
  - Gem@2.6.14

Frontend Languages:
- ECMAScript6 with jQuery@3.2.1
- HTML5 generated with Slim@3.0.8
- CSS generated with SASS@3.5.3

### Stack
##### Frontend:
- Javascript
- Bootstrap4
- HTML5
- Slim
- jQuery
- SASS

##### Backend:
- Ruby
- Rails5
- YARV
- MRI
- MySQL
- Puma and Cowboy

##### Infrastructure:
- Heroku
- RVM
- ClearDB
- Github
- Travis
