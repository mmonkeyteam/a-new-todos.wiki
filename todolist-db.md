# Todolist Database

A todolist is a collection of activities. Each activity has various features and we will describe them better below.

## 1.  Database SQL scripts: [todolist.sql](https://github.com/mmonkeyteam/a-new-todos/blob/develop/todolist-service/db/todolist-ddl.sql)
## 2. Entities description:

    todolist

    This entity represent the link between the **user** and the related **activities**.
     
    activity

    A single task part of a todolist. Must have a priority between 1 and 10, a status and type that 
      characterizes it

    status

    The status of an activity. Possible values (right now) are: CREATED, IN_PROGRESS, COMPLETED

    label

    A label is a string that characterizes an activity. Is defined by the user.

    type

    The type of an activity. Possible values (right now) are: TASK, REPEATING_TASK, TIMED_TASK.
      - REPEATING_TASK: a task that repeat periodically in time.
      - TIMED_TASK: a task that have a fixed completion date.  
   

## 3. Last diagram version:

![todolist](https://github.com/mmonkeyteam/a-new-todos/blob/develop/todolist-service/db/todolist-schema-v1.jpg)