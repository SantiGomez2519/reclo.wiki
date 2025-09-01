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
  - `Fix:` bug fixes  
  - `Feat:` new features  
  - `Refactor:` code changes that don’t add features or fix bugs  
  - `Docs:` documentation updates  
  - `Style:` formatting or styling changes (no logic)  
  - `Test:` adding or fixing tests  
  - `Chore:` maintenance tasks (dependencies, builds, configs)  

**Message Format:**  
```
<type> | <action>
```

**Examples:**
- `fix: resolve cart total calculation issue`  
- `feat: add user login functionality`  
- `refactor: update login logic for readability`  

- **Use Imperative Mood:**  
- Write commit messages as if giving a command.  
- Example: `add user authentication` ✅, not `added user authentication` ❌.  