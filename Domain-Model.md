## UML class diagram

<img width="760" alt="UML class diagram" src="https://github.com/Pichayanon/ku-polls/assets/115008962/7c8f4e11-ba74-4eb7-b805-b6c8f56d044a">

## Explanation
When users vote in poll questions. Vote model will record the choice and user.

```User``` : Represent user.

```Question``` : Represents a question in the poll.

```Choice``` : Represents a choice in the poll question.

```Vote``` : Represent vote that records choice and user.

## Relation

A ```Question``` can have many ```Choice```.

A ```User``` can have many ```Vote```, but question must be different.

A ```Vote``` have only 1 ```Choice``` and ```User```.
