# 🔐 How to sign commits (GPG)

Afin que vos commits soient marqués **“Verified”** sur GitHub, vous devez configurer une **clé GPG** et signer automatiquement vos commits.

---

## ✅ Étape 1 – Vérifier GPG sur votre machine

```bash
gpg --version
```

Si la commande n’est pas reconnue, installez GPG :

* **macOS** : `brew install gnupg`
* **Linux (Debian/Ubuntu)** : `sudo apt install gnupg`
* **Windows** : Installez Gpg4win : [https://gpg4win.org/](https://gpg4win.org)

---

## ✅ Étape 2 – Générer une nouvelle clé GPG

```bash
gpg --full-generate-key
```

Répondez aux questions comme suit :

* Type de clé : `1` (RSA and RSA)
* Taille : `4096`
* Expiration : selon vos préférences (par ex. `1y`)
* Nom et email : **utilisez l’adresse mail associée à votre compte GitHub**
* Mot de passe : choisissez-en un sécurisé

---

## ✅ Étape 3 – Lister vos clés GPG

```bash
gpg --list-secret-keys --keyid-format=long
```

Résultat attendu (exemple) :

```
/home/vous/.gnupg/secring.gpg
------------------------------
sec   rsa4096/ABCDEF1234567890 2024-06-20 [SC]
      (identité ici)
```

Copiez l’**ID de clé** (ex. : `ABCDEF1234567890`)

---

## ✅ Étape 4 – Ajouter la clé à Git

```bash
git config --global user.signingkey ABCDEF1234567890
git config --global commit.gpgsign true
```

---

## ✅ Étape 5 – Ajouter la clé publique à GitHub

Exportez votre clé publique :

```bash
gpg --armor --export ABCDEF1234567890
```

Copiez la sortie, puis :

1. Allez sur [https://github.com/settings/keys](https://github.com/settings/keys)
2. Cliquez sur **"New GPG key"**
3. Collez la clé, validez

---

## ✅ Étape 6 – Vérification

Faites un test :

```bash
git commit -m "Test commit signé"
```

Puis poussez et vérifiez sur GitHub : le commit doit afficher le badge **"Verified"** ✅

---

## ℹ️ En cas d’erreur : `gpg: signing failed: Inappropriate ioctl`

Ajoutez cette ligne à votre config Git :

```bash
git config --global gpg.program $(which gpg)
```

Et assurez-vous que l’agent GPG fonctionne.

