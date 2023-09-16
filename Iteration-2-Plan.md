## Goal

Improve the navigation and page layout, add an end date to polls, add some useful methods so that views can query a poll using methods instead of testing attributes directly, and externalize data for security and portability.

## Features

1. Polls may include an end date. After that, visitors will be unable to vote. If you haven't already, you can vote anytime after the poll opens.
2. With unit tests, the question contains methods for `is_published` and `can_vote`.
3. The visitor can return to the polls list screen or view the results without voting from any page.
4. Visitors can navigate directly to the poll results page using the poll index.
5. Improve the appearance of the voting results page.
6. Visitors who enter the URL of an unpublished poll will be sent to the poll list page.
7. If a visitor navigates to the wrong page, an error message shows on the index page.

## Milestone

1. Polls can now specify an end date. Visitors will no longer be able to vote after this date.
2. Visitors can navigate easily. They can go back to the poll list screen or view the results without voting from any page.

## Tasks

All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/xNatthapol/projects/1/views/3).
