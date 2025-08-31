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


### 🖼️ Views

Views are responsible only for displaying data and should remain free of business logic. Keep them clean, simple, and focused on presentation.

- **Blade templating:** Use `.blade.php` for all views.  
- **No raw PHP:** Never use `<?php ?>` tags inside views.  
- **Getters:** Access object attributes via getters (e.g., `$product->getId()`).  
- **Layout extends:** All views extend `layouts.app`. Admin views extend `layouts.admin`.  
- **CSS management:** Application-wide styles go in `app.css`. Admin-specific styles go in `admin.css`.  
- **Translations:** Always use the `lang()` function for text. Only display raw text if it comes from a variable.  
- **Section definitions:** Define `title`, `subtitle`, and `content` sections clearly.  
- **Organize views by feature:** Place each view in a folder named after its feature/controller (e.g., `products/available.blade.php`).  

### 🛤️ Routes

Routes define the entry points to your application. They should remain simple, consistent, and always map directly to controller methods. Follow RESTful conventions to ensure clarity and maintainability.

- **Named routes:** Always use named routes in views and controllers to simplify references and make URL changes easier to manage.  
- **Controller mapping:** Each route must correspond to a controller method.  
- **Simple and clear URIs:** Use descriptive and intuitive URIs. Avoid unnecessary verbs in the path, since HTTP methods already define the action.  
  - Example: Use `/users/{id}` instead of `/getUserInfo`.  
  - Example: Use `/products` instead of `/getProducts`.  
- **Consistent naming:** Keep route names aligned with their controller methods for readability.  
- **Avoid deep nesting:** Keep routes flat whenever possible to maintain clarity.  
- **Parameter naming:** Use meaningful parameter names (e.g., `{id}`, `{userId}`).  

```php
Route::get('/home', 'App\Http\Controllers\HomeController@index')->name('home.index');
Route::post('/login', 'App\Http\Controllers\AuthController@login')->name('auth.login');

Route::get('/products/available', 'App\Http\Controllers\ProductController@available')->name('product.available');
Route::get('/products/create', 'App\Http\Controllers\ProductController@create')->name('product.create');
Route::post('/products/save', 'App\Http\Controllers\ProductController@save')->name('product.save');
Route::get('/products/{id}', 'App\Http\Controllers\ProductController@show')->name('product.show');
```