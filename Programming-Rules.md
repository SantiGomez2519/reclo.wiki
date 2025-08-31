## Reclo - Laravel Project Style Guide

### 👨‍💻 Controllers

Controllers should stay clean, simple, and focused on handling HTTP requests. Business logic belongs in services, repositories, or helpers.

- **Single Responsibility**: Focus only on a specific resource or functionality.  
- **Return and Parameter Types**: Always declare return types and specify parameter types.  
- **Clear Method Names**: Methods should clearly describe their purpose.  
- **Thin Controllers**: Delegate reusable logic to services or helpers.  
- **Passing Data to Views**: Use `$viewData` to send information to views.  
- **Session Data**: Use session variables to send messages or alerts.  
- **Translations**: Use language files (`/lang`) for all text output.  
- **Error Handling**: Handle errors gracefully and return informative messages.  

### 🗄️ Models

Models should represent a single entity in the application and encapsulate all logic directly related to that entity. They must remain consistent, secure, and follow Laravel’s Eloquent conventions.

- **Single Responsibility**: Each model represents one entity only (e.g., `User`, `Order`) and contains logic related solely to that entity.  
- **Attributes & Documentation**: Clearly document all attributes and relationships. Separate primitive from non-primitive attributes with a space.
```php
/**
 * $this->attributes['id'] - int - contains the primary key
 * $this->attributes['name'] - string - contains the name
 * $this->orders - Order[] - contains associated orders
 */
```  
- **Encapsulation**: Use getters and setters for properties instead of directly exposing internal state.  
- **Timestamps**: Always implement getters for `created_at` and `updated_at`.  
- **Relationships**: Define relationships using Eloquent methods: `hasOne`, `hasMany`, `belongsTo`.  
- **Mass Assignment Protection**: Use `$fillable` or `$guarded` to secure models against mass-assignment vulnerabilities.  
- **Validation**: Centralize validation logic in dedicated **Form Request classes**. For simple cases, validation can be performed inside the model itself.  
- **Business Logic**: Keep business logic that modifies model data inside the model class.  
- **Database Abstraction**: Always use Eloquent’s query builder or relationship methods.  
- **Primary Keys**: Do not create setters for primary keys like `id`.  


### VIews

### Routes