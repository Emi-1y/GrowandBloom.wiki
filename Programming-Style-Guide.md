# Laravel Plant Manager — Code Style Guide

## Style Guide
**Objective**

To ensure consistency and maintain a clean and organized codebase throughout the project, Laravel Pint will be used as the official code formatting tool.

Laravel Pint is Laravel’s formatter based on PHP-CS-Fixer, designed to automatically apply coding style conventions across the project. Its use helps standardize aspects such as:

- Indentation
- Whitespace
- Line spacing
- File formatting
- General code organization

Using Laravel Pint allows all team members to follow the same formatting conventions, reducing style inconsistencies and improving code readability and maintenance.

**Installation**

If Laravel Pint is not installed in the project, run the following command:
```bash
composer require laravel/pint --dev
```
Code Formatting and Validation

Before pushing any new changes to the repository, developers must run Laravel Pint on every modified or newly created file to verify compliance with the project’s style standards.

To automatically format a specific file:
```bash
./vendor/bin/pint path/to/file
```
On Windows systems, the following alternative command can be used:
```bash
vendor\bin\pint path\to\file
```
If only validation is required without applying automatic changes, run:
```bash
./vendor/bin/pint path/to/file --test
```
Laravel Pint is responsible only for maintaining code formatting consistency within the project. Decisions related to architecture, naming conventions, MVC structure, routes, and general project organization are defined separately in the programming guidelines.
For additional information about configuration and usage, refer to the official Laravel Pint documentation: [Laravel Pint Documentation](https://laravel.com/docs/12.x/pint)