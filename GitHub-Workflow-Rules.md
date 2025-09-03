### 🐙 GitHub Workflow

To keep the repository clean, consistent, and collaborative, follow these rules for branches, commits, and pull requests.

---

#### Branch Naming Convention

Use the format:  
`<team-member>/feature/<description>`

- **Description:** Short, clear, and descriptive of the task.
- **Separators:** Use hyphens `-` between words.

**Examples:**

- `isa/feature/submit-review`
- `santi/feature/login`

---

#### Branch Workflow

- **Main Branch (`main`):**

  - Production-ready code only.
  - Merges happen **after full testing and approval**.

- **Development Branch (`dev`):**

  - Integration branch.
  - Team members merge their personal feature branches here.
  - Used for testing and review before merging into `main`.

- **Feature Branches:**

  - Each developer works on a branch created from `dev`.
  - After completing a task, open a **Pull Request (PR)** into `dev`.
  - The team reviews, runs tests, and checks code quality.

- **Final Merge:**
  - Once all features are tested in `dev`, merge into `main`.

---

#### Commit Best Practices

- **Small, Atomic Commits:**

  - Each commit should address a single task or change.
  - Avoid unrelated changes in one commit.

- **Commit Message Structure:**  
  Use prefixes to indicate the type of change:

  **General Purpose Types:**

  - `Feat:` new features or functionality additions
  - `Fix:` bug fixes and error corrections
  - `Update:` general updates, improvements, or modifications to existing code
  - `Refactor:` code restructuring without adding features or fixing bugs
  - `Docs:` documentation updates or additions
  - `Style:` formatting, styling changes, or code cleanup (no logic changes)
  - `Test:` adding, updating, or fixing tests
  - `Chore:` maintenance tasks (dependencies, builds, configs, tooling)

  **Laravel-Specific Types:**

  - `Model:` creating, updating, or modifying Eloquent model classes
  - `Migration:` creating, updating, or modifying database migrations
  - `Controller:` creating, updating, or modifying controller classes
  - `View:` creating, updating, or modifying Blade templates and views

**Message Format:**

```
<Type> | <Action>
```

**When to Use Each Type:**

- Use **general types** (`Feat`, `Fix`, `Update`) for broad, multi-file changes or major features
- Use **Laravel-specific types** (`Model`, `Migration`, `Controller`, `View`) when working exclusively on those components
- Example: Use `Feat` for "Add user authentication system" but `Model` for "Create User model class"

**Examples:**

- `Feat | Add user authentication system`
- `Fix | Resolve cart total calculation issue`
- `Update | Improve validation rules across models`
- `Refactor | Simplify user service logic`
- `Model | Create all model classes with standard structure`
- `Migration | Create database tables for core entities`
- `Controller | Add basic controller templates`
- `View | Create product listing and detail pages`

- **Use Imperative Mood:**
- Write commit messages as if giving a command.
- Example: `add user authentication` ✅, not `added user authentication` ❌.
