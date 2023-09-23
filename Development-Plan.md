## Process

The application will be implemented in 4 iterations. Each iteration has a duration of one week.

At the start of each iteration, the project pland and project requirements are reviewed and updated as necessary, and an iteration plan is created. A task board and issues are used to record and track work and defects.

## Timeline

| Iteration | Features |
| :-------: | :------- |
|     1     | Display a list of the most recent poll questions. |
|           | Each poll question is linked to a page that displays the question and a list of choices. |
|           | Visitor can choose a poll question and vote on it. His/her vote is counted toward the total. |
|           | Visitor can see the total votes for each choice on a poll question after voting. |
|           | Every poll has a publication date (start date) and is only visible on or after that date. |
|           | The poll questions and responses are saved in a database. |
|           | The administrator has the ability to add or modify poll questions and choices. |
|     2     | Polls may include an end date. After that, visitors will be unable to vote. If you haven't already, you can vote anytime after the poll opens. |
|           | With unit tests, the question contains methods for `is_published` and `can_vote`. |
|           | The visitor can return to the polls list screen or view the results without voting from any page. |
|           | Visitors can navigate directly to the poll results page using the poll index. |
|           | Improve the appearance of the voting results page. |
|           | Visitors who enter the URL of an unpublished poll will be sent to the poll list page. |
|           | If a visitor navigates to the wrong page, an error message shows on the index page. |
|     3     | Visitors must authenticate (login) before submitting or changing votes. |
|           | An authenticated user can only vote once per poll. |
|           | During the voting period, a user can change his vote on a poll, and his new vote replaces his previous vote. |
|           | If a user selects a poll on which he has previously voted, the list of choices shows which choice he/she has previously selected. |
|           | When a user submits a vote, they receive visual confirmation of their vote, such as a message on the next page they are shown. |
|           | A visitor can login and logout. |
|           | The "Login" and "Logout" links will show up similarly on all web pages, in the same place for easy access. |
|     4     | Displays all published polls sorted by date from newest to oldest. |
|           | Create data fixtures. |
|           | Create a Markdown file `Installation.md` containing instructions for how to install and configure the app. |
|           | Add "How to Run" instructions in `README.md` that include using the virtual environment. |
|           | Code cleanup by using flake8. |
|           | Resolve and close all issues, including peer review. |
|           | Create a Release and Tag on GitHub. |

## Milestones

| Iteration | Milestone |
| :-------: | :-------- |
|     1     | Application displays a list of active polls and allows voting on each poll. |
|           | The application displays the total number of "votes" for each choice in a poll. The outcomes are persistent across restarts. |
|     2     | Polls can now specify an end date. Visitors will no longer be able to vote after this date. |
|           | Visitors can navigate easily. They can go back to the poll list screen or view the results without voting from any page. |
|     3     | Visitors can login and logout. |
|           | During the voting period, only logged-in visitors can vote once per poll. |
|     4     | All published polls are displayed sorted by date, from newest to oldest. |
|           | `Installation.md` contains instructions for how to install and configure the app. |
|           | "How to Run" instructions are added to the `README.md`. |
|           | Code cleanup. |

## Technology and Tools
- Python programming language to implement the application.
- Django web framework.
- Github for source code repository, issue tracking, and automatic testing.
- Github Wiki for project documents.
- Github Project for backlog, task planning, and task boards iteration work management.



