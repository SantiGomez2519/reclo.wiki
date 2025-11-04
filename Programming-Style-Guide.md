## Laravel Pint

Laravel Pint is a code formatting tool for Laravel projects. It ensures your PHP code follows consistent style conventions by leveraging PHP CS Fixer and adhering to PSR-12 coding standards, which are widely recognized in the PHP community.

### Why Use Laravel Pint?
- **Code formatting**: Automatically enforces Laravel’s style guidelines.
- **Code quality**: Keeps the codebase clean, consistent, and easy to maintain.

### When and Where to Use Pint
- **Where**: Install Pint in your project’s root directory (the same place as `composer.json`).
- **When**:
  - Before committing changes, to ensure a consistent format across the project.
  - In CI pipelines, to automatically enforce style rules.
  - In this repository, Pint runs via GitHub Actions on the `dev` and `main` branches.

### Installation
Run the following command in the project’s root directory:

```bash
composer require laravel/pint --dev
```

### Usage

Apply Pint’s formatting rules by running in the project’s root directory:

```bash
./vendor/bin/pint
```