### Rough Notes

tables
- Issues, Epics, Projects, ProjectMember, Projects_Teams

- Users
- UserRoles: admin, other???
- Teams, TeamMembers, TeamMembers_TeamRoles, TeamRoles


- admin:
  - modify user roles
  - add users
- team lead:
  - change team and team roles of users in their team
  - create/edit projects associated with that team
  - create/change epics
  - create and complete sprints
- project lead
  - create/edit projects
  - create/change epics
- software engineer I/II
  - change/create issues


- issue: title, description, created at, updated at, time estimate, time logged, epic
- project: team (at least one), members and project roles (at least 1 project lead), ticket prefix

dashboard
- Admin: create user, modify user role
- Issue Board
- Project/Epic/Issue Manager
  - display projects, with buttons to view details or expand
    - view epics: takes you to a page with the epics for that project on the left and issues on the right
     - title at the top for the project and epic with view details buttons under both
- Issue Search
  - filter by project, epic, dumb string matching
  - table with project, epic, ticket name, title