#### ITER

Iterate over things

| Parameter | Description                                              | Valid values             | Default value | Required |
| :-: | :-: | :-: | :-: | :-: 
| what      | What to iterate over                                     | ONLINE_PLAYERS           |               | true     |
| perm      | A permission to filter players if what == ONLINE_PLAYERS | Any permission           |               | true     |
| actions   | Sub actions which can use the result of this operation   | An array/list of actions |               | true     |

##### ONLINE_PLAYERS

When iterating over online players, the following variables are defined:

| Variable         | Description                    |
| :-:              | :-:                            |
| iter_locX        | The x-coordinate of the player |
| iter_locY        | The y-coordinate of the player |
| iter_locZ        | The z-coordinate of the player |
| iter_name        | The name of the player         |
| iter_displayname | The display name of the player |
| iter_uuid        | The UUID of the player         |
| iter_health      | The health of the player       |
| iter_level       | The XP level of the player     |
| iter_food        | The food level of the player   |

#### REPEAT

The repeat action starts a timer that will repeatedly call its sub-actions until the iteration variable has reached its end.
This is similar to what a for loop does in Java, where iterative variable is `i`:

```java
for (int i = start; increment > 0 ? i <= to : i >= to; i += increment)
    actions();
```

Available parameters are:

| Parameter  | Description                                                                       | Valid values             | Default value | Required |
| :-: | :-: | :-: | :-: | :-: |
| period     | The delay between two iterations in ticks                                         | Integer, >= 1            | 20            | false    |
| delay      | The delay before the first execution of the sub-actions                           | Integer, >= 0            | 20            | false    |
| from       | The iteration start variable, inclusive                                           | Integer                  | 0             | false    |
| to         | The iteration end variable, inclusive                                             | Integer                  | 9             | false    |
| increment  | The amount that the loop variable will be incremented with each iteration         | Integer                  | 1             | false    |
| counterVar | The variable through which the loop counter will be made available to sub-actions | Variable name            | i             | false    |
| actions    | Sub actions which will be executed with each loop cycle                           | An array/list of actions |               | true     |

The loop counter is available through the variable named by `counterVar`.

#### WAIT

Wait executes a set of tasks with a certain delay.

| Parameter | Description                                                 | Valid values             | Default value | Required |
| :-: | :-: | :-: | :-: | :-: |
| duration  | The delay before the execution of the sub-actions, in ticks | Integer, >= 0            | 20            | false    |
| actions   | Sub actions which will be executed after the delay          | An array/list of actions |               | true     |
