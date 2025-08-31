## Laravel Project Style Guide

### Controllers

Controllers should stay clean, simple, and focused on handling HTTP requests. Business logic belongs in services, repositories, or helpers.

- **Single Responsibility**: Focus only on a specific resource or functionality.  
- **Return and Parameter Types**: Always declare return types and specify parameter types.  
- **Clear Method Names**: Methods should clearly describe their purpose.  
- **Thin Controllers**: Delegate reusable logic to services or helpers.  
- **Passing Data to Views**: Use `$viewData` to send information to views.  
- **Session Data**: Use session variables to send messages or alerts.  
- **Translations**: Use language files (`/lang`) for all text output.  
- **Error Handling**: Handle errors gracefully and return informative messages.  

### Models

### VIews

### Routes