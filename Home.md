# 📌 Fonctionnement du processus de travail

## 1️⃣ **Commits signés obligatoires**

Tous les commits doivent être **signés** de manière à apparaître comme **"Verified"** sur GitHub.

👉 Suivez la procédure décrite dans la section [📖 *How to sign commits*](https://github.com/DeepWaveTechnology/ScrapLook/wiki/How-to-sign-commits) pour configurer la signature de vos commits avec GPG ou SSH.

> 🚫 Les *pull requests* contenant des commits non signés seront **refusées automatiquement**.

---

## 2️⃣ **Travail en branche**

* Créez une branche dédiée pour chaque nouvelle fonctionnalité, correctif ou tâche.
* Nommez vos branches de manière claire et cohérente, en suivant cette convention :

| Type      | Préfixe     | Exemple                     |
| --------- | ----------- | --------------------------- |
| Fonction  | `feature/`  | `feature/ajout-auth`        |
| Correctif | `fix/`      | `fix/login-bug`             |
| Refactor  | `refactor/` | `refactor/api-service`      |
| Docs      | `docs/`     | `docs/update-readme`        |
| Test      | `test/`     | `test/email-filtering`      |
| Chore     | `chore/`    | `chore/update-dependencies` |

> 🔍 Les noms de branches doivent être **en anglais si possible**, **kebab-case**, et décrire précisément le contenu du travail.

---

## 3️⃣ **Merge via Pull Request (PR)**

* Toute intégration dans `main` doit se faire via une **Pull Request** (*merge request*).
* Chaque PR doit être **relue et approuvée par au moins un autre membre** de l'équipe avant d'être fusionnée.
* La branche `main` est protégée : les push directs y sont interdits.

---

## 4️⃣ **Convention de commits**

Les messages de commit doivent être **structurés** et liés à une issue GitHub lorsqu’ils en concernent une.

### 🎯 Syntaxe obligatoire

```bash
[#{issueId}] - Message clair et concis au présent
```

### ✅ Exemples corrects

```bash
[#17] - Add Microsoft OAuth login flow
[#23] - Fix issue with email preview rendering
[#12] - Refactor Prisma client instantiation
```

> ✅ Lorsque vous utilisez cette syntaxe, GitHub transforme automatiquement `[#12]` en **lien cliquable vers l’issue n°12**.

### ⛔ Exemples à éviter

* `commit final`
* `update`
* `bugfix`
* `ok c bon lol`

---

### 🔗 Fermer automatiquement une issue via commit

Utilisez les mots-clés suivants dans vos commits ou pull requests pour **fermer une issue automatiquement** lorsque la branche est mergée dans `main` :

```bash
fixes #42
closes #42
resolves #42
```

> Cela fonctionne aussi dans le champ de description d'une Pull Request.
