The application has been created by using Model-View-Controller (MVC).
MVC has been used here for dynamical functionality without reloading the website.

## Model 
A central component manages data logic and methods. Here are created prototypes to manage a local storage object and main app functionality like adding, updating and deleting task of the list.

### Parameters: 
1. Storage object

### Prototypes:
1. create (creates a new todo model and saves it in the storage)
2. read (finds and returns a model in storage, if the query isn’t given, returns everything)
3. update (updates a model, every action based on unique ID)
4. remove (removes a model from storage)
5. removeAll (removes all data from storage)
6. getCount (counting active, completed and total tasks by finding the in the storage

## View 
An output representor displays and manages the user interactions with the application, manipulates DOM structure and represents its functionality.

### Entry points:
1. bind (takes a todo application event and registers the handler)
2. render (renders the given command with the options)

## Controller
A third part of the MVC pattern connects model and view by converting inputs from the View for the Model component.

### Parameters: 
1. Model object
2. View object

### Prototypes:
1. setView (loads and initialize the view)
2. showAll (displays all items in the todo-list)
3. showActive (renders uncompleted tasks)
4. showComplited(renders completed tasks)
5. addItem (creates new todo task, saving it in the local storage by adding ID)
6. editItem (starts editing mode of todo task by matching with the correct ID)
7. editItemSave (successfully edits item and save the changing by using matched ID)
8. editItemCancel (cancels the item editing mode)
9. removeItem (removes item from to-do-list and storage by using its ID as a parameter)
10. removeCompletedItems (removes all completed tasks)
11. toggleComplete (gives ID and updates the state of completeness of task in the storage)
12. toggleAll (change the state of completeness of the tasks: on/off)

## Storage Object
Manages data storage by using the local session storage.

## Helpers
A bunch of helper methods for querying the selectors and encapsulating the DOM.

## Template
Delivers template function to display list items, change button states, escape characters.