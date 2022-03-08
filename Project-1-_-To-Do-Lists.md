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

