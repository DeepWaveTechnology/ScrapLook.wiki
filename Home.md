# 📌 Fonctionnement du processus de travail

## 1️⃣ **Commits signés obligatoires**

Tous les commits doivent être **signés** de manière à apparaître comme **"Verified"** sur GitHub.

👉 Suivez la procédure décrite dans la section [📖 *How to sign commits*](https://github.com/DeepWaveTechnology/ScrapLook/wiki/How-to-sign-commits) pour configurer la signature de vos commits avec GPG ou SSH.

> 🚫 Les *pull requests* contenant des commits non signés seront **refusées automatiquement**.

---

## 2️⃣ **Travail en branche**

* Créez une branche dédiée pour chaque nouvelle fonctionnalité, correctif ou tâche.
* Nommez vos branches de manière claire et cohérente (ex. : `feature/ajout-auth`, `fix/login-bug`, `refactor/api-service`).

---

## 3️⃣ **Merge via Pull Request (PR)**

* Toute intégration dans `main` doit se faire via une **Pull Request** (*merge request*).
* Chaque PR doit être **relue et approuvée par au moins un autre membre** de l'équipe avant d'être fusionnée.
* La branche `main` est protégée : les push directs y sont interdits.
