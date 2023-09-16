## UML class diagram

<img width="674" alt="image" src="https://github.com/xNatthapol/ku-polls/assets/115071646/63c2e74b-8a8a-42d7-baee-ee485abdc522">

## Explanation

- **Question:** Represents a poll question with the attribute `question_text`. It has a one-to-many relationship with Choice, which is represented by the `/choice_set`. It means that one question can have many choices.

- **Choice:** Represents a choice of poll question with the attribute `choice_text`. It has a many-to-one relationship with Question, which is represented by the attribute `question`. The `/votes` means that votes are a computed attribute.

- **Vote:** Represents a vote with the attributes `user` and `choice`. This class represents the relationship between a user and their vote.

- **User (from django.contrib.auth):** Represents a user in Django’s authentication system. It provides Django's built-in User model attributes, such as `username`, `password`, and `first_name`.