## Laravel Project Style Guide

### Controllers

Controllers should stay clean, simple, and focused on handling HTTP requests. Business logic belongs in services, repositories, or helpers.

- Single responsability: Each controller should focus on handling a specific resource or functionality.
- Return and parameter types: Every method must declare return types, and parameters must specify their data types.
- Method names should clearly reflect their purpose.
- Keep controllers thin: delegate logic to helper classes.

### Models

### VIews

### Routes