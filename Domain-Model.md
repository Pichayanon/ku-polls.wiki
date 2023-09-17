## UML class diagram

<img width="993" alt="UML class diagram" src="https://github.com/Pichayanon/ku-polls/assets/115008962/8cf97fb2-4bfc-4683-a6c8-61ffbad90bbb">

## Explanation
When users vote in poll questions. Vote model will record the choice and user.

```User``` : Represent user.

```Question``` : Represents a question in the poll question.

```Choice``` : Represents a choice in the poll question.

```Vote``` : Represent vote that records choice and user.

## Relationship

A ```Question``` can have many ```Choice```.

A ```User``` can have many ```Vote```, but question must be different.

A ```Vote``` have only 1 ```Choice``` and ```User```.
