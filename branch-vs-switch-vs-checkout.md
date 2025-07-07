Sure! Here's the English version of your Git branch commands overview in clean Markdown format:

---

# 🌿 Working with Branches in Git

## 🧱 1. `git branch`

Used **only to create a new branch**, but **does not switch you to it**.

```bash
git branch feature/login_system
```

➡️ Creates a new branch called `feature/login_system`.
🔹 You remain on the current branch (e.g., `main`).

---

## 🔀 2. `git switch`

A **newer command** (since Git 2.23) made **specifically for working with branches**.

* Switch to an existing branch:

  ```bash
  git switch develop
  ```

* Create and switch to a new branch:

  ```bash
  git switch -c feature/login_system
  ```

✅ **Recommended for modern Git usage** – clean, readable, and safe.

---

## 📦 3. `git checkout`

An **older, more universal command**, used for:

* switching branches

* restoring files

* checking out older commits

* Switch to an existing branch:

  ```bash
  git checkout feature/login_system
  ```

* Create and switch to a new branch:

  ```bash
  git checkout -b feature/login_system
  ```

* Restore a specific file:

  ```bash
  git checkout file.txt
  ```

---

## ✨ Summary

| Command        | Create Branch | Switch Branch | Restore Files | Recommended Use            |
| -------------- | ------------- | ------------- | ------------- | -------------------------- |
| `git branch`   | ✅             | ❌             | ❌             | Only for creating branches |
| `git switch`   | ✅ (`-c`)      | ✅             | ❌             | Modern, readable approach  |
| `git checkout` | ✅ (`-b`)      | ✅             | ✅             | Older, universal command   |

---
