# Exercise 1

* Add a item to a list to add a to do.
* Remove item from list when done.

``` python
>>> todo = []           
>>> 
```

Now to add a task to the todo list decide where you want it to go:

* At the start
* At the end
* Somewhere else

This decision will only show up once the first task is inserted.
Python has an append method on lists so we can add a new task at the end of the list.

``` python
>>> todo.append('Task 1')
>>> todo
['Task 1']
```

Adding more tasks.

``` python
>>> todo.append('Task 2') 
>>> todo.append('Task 3') 
>>> todo
['Task 1', 'Task 2', 'Task 3']
```

The tasks being added at the end of the list.
The first todo list will treat the tasks as a set.

## Encapsulation

Encapsulation and domain specificific languages are related.
We want to think in terms of tasks and todo lists not
python lists.

``` python
todo = []

def addtask(task):
    todo.append(task)
```

``` python
>>> from List001 import *
>>> todo
[]
>>> addtask("T1") 
>>> todo
['T1']
```