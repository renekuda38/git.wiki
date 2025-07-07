Samozrejme! Tu je upravená verzia bez zbytočných nadpisov ako `bash`, `Copy`, `Edit`:

---

# 🌿 Práca s vetvami v Gite

## 🧱 1. `git branch`

Používa sa **iba na vytvorenie novej vetvy**, ale **neprepne ťa na ňu**.

```bash
git branch feature/login_system
```

➡️ Vytvorí novú vetvu `feature/login_system`.
🔹 Zostávaš na aktuálnej vetve (napr. `main`).

---

## 🔀 2. `git switch`

Je to **novší príkaz** (od Git 2.23) určený **čisto na prácu s vetvami**.

* Prepnutie na existujúcu vetvu:

  ```bash
  git switch develop
  ```

* Vytvorenie a prepnutie na novú vetvu:

  ```bash
  git switch -c feature/login_system
  ```

✅ **Odporúčaný spôsob pri modernej práci s Gitom** – prehľadný, čitateľný a bezpečný.

---

## 📦 3. `git checkout`

**Starší, univerzálnejší príkaz**, používa sa aj na:

* prepínanie vetiev

* obnovu súborov

* checkout starších commitov

* Prepnutie na existujúcu vetvu:

  ```bash
  git checkout feature/login_system
  ```

* Vytvorenie novej vetvy a prepnutie na ňu:

  ```bash
  git checkout -b feature/login_system
  ```

* Obnovenie konkrétneho súboru:

  ```bash
  git checkout file.txt
  ```

---

## ✨ Zhrnutie

| Príkaz         | Vytvorenie vetvy | Prepnutie vetvy | Obnova súborov | Odporúčané použitie        |
| -------------- | ---------------- | --------------- | -------------- | -------------------------- |
| `git branch`   | ✅                | ❌               | ❌              | Len na vytvorenie vetvy    |
| `git switch`   | ✅ (`-c`)         | ✅               | ❌              | Moderný, čitateľný prístup |
| `git checkout` | ✅ (`-b`)         | ✅               | ✅              | Starší, univerzálny príkaz |

---
