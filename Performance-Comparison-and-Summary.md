## The results of comparison between two web applications:
1. [todo-list-app](https://merimadzc.github.io/todo-list-app-testing/)
2. [todolistme](http://todolistme.net/)

## Comparison

|                  | todo-list-app | todolistme |
|------------------|---------------|------------|
| Loading          | 56.7 ms       | 698.5 ms   |
| Scripting        | 74.4 ms       | 10936.6 ms |
| Rendering        | 31.5 ms       | 2495.2 ms  |
| Requests         | 11            | 64         |
| Transferred      | 0 B           | 20.6 KB    |
| Finish           | 265 ms        | 9.22 s     |
| DOMContentLoaded | 196 ms        | 2.53 s     |
| Load             | 251 ms        | 9.16 s     |
| Resources        | 11            | 53         |

## Summary

### todo-list-app

| Pros(+)                                         | Cons (-)                  |
|-------------------------------------------------|---------------------------|
| Simple design                                   | Limited functionality     |
| Basic functionality, easy to understand         | Only local storage in use |
| Based on MVC, which is easy to read and develop |                           |
| Low data transfer                               |                           |
| Low memory consumption                          |                           |
| Clean and readable code                         |                           |
| Page loads fast                                 |                           |
| Page doesn’t need a large amount of memory      |                           |

### todolistme

| Pros(+)                                    | Cons (-)                  |
|--------------------------------------------|---------------------------|
| Many functionalities                       | Slow loading time         |
| The data can be saved locally and remotely | Memory consumption        |
| Possible create Account                    | Code isn't good organized |

**Comparison was performed using the Developer Tools in Google Chrome Browser on a Linux machine.**