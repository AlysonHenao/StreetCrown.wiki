# Style Guide

## Objective

To maintain a uniform and consistent format throughout the project, StreetCrown will use **Laravel Pint** as the official code formatting tool.

Laravel Pint is Laravel’s code formatter based on PHP-CS-Fixer, and it allows automatically standardizing style aspects such as:

- Indentation  
- Whitespace  
- Code organization  
- Line breaks  
- General PHP file formatting  

The objective of using Laravel Pint is to reduce unnecessary differences between files written by different team members and ensure a cleaner, more readable, and homogeneous codebase.


## Mandatory use in the project

All team members must run Laravel Pint before making a commit or push to the repository.

No changes should be uploaded to the repository without being previously formatted with Pint.


## Execution

To run Laravel Pint across the entire project:

`./vendor/bin/pint`

On Windows, if the previous command does not work, you can use:

`vendor\bin\pint`


## When it should be executed

Laravel Pint must be executed in the following cases:
- Before making a commit  
- Before opening a pull request  
- After refactoring code  
- After resolving merge conflicts  
- Before delivering a completed feature  

## Important note

Laravel Pint does not replace the project's architecture or programming rules.  
Pint is responsible for code formatting, while decisions about MVC structure, naming, route usage, organization of controllers, models, views, and dependencies are defined in the [Programming Rules](Reglas-de-Programación) page.