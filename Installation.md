# Installation

Cette page décrit comment installer et démarrer le projet privé `autocaster`.  
Le dépôt `autocaster` est privé : vous devez disposer d'un accès (clé SSH configurée ou Personal Access Token). Ne divulguez jamais votre clé privée ni votre token.

## Prérequis
- Git
- Node.js (version LTS recommandée, ex. Node 20 LTS) et npm
- (Recommandé) nvm pour gérer les versions de Node.js
- Accès au dépôt privé `nicolemachino/autocaster` (clé SSH ou Personal Access Token avec droits `repo`)

---

## 1. Installer Git
Debian/Ubuntu :
```bash
sudo apt update
sudo apt install -y git
```
macOS (Homebrew) :
```bash
brew install git
```
Windows :
- Télécharger et installer depuis https://git-scm.com/ ou utiliser winget/chocolatey :
```powershell
winget install --id Git.Git -e --source winget
```

---

## 2. Installer Node.js
Avec nvm (recommandé) :
```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
# puis redémarrer le shell ou :
source ~/.nvm/nvm.sh

nvm install --lts
nvm use --lts
```
Sans nvm : télécharger l'installateur LTS depuis https://nodejs.org/ ou installer via le gestionnaire de paquets de votre OS.

Vérifier :
```bash
node -v
npm -v
```

---

## 3. Accès au dépôt privé
Le dépôt `autocaster` est privé. Configurez l'un des accès suivants :

- SSH (recommandé) :
  - Générer une clé SSH si nécessaire : `ssh-keygen -t ed25519 -C "votre@email"`
  - Ajouter la clé publique (contenu de `~/.ssh/id_ed25519.pub`) dans GitHub → Settings → SSH and GPG keys.
  - Cloner via SSH (voir ci‑dessous).

- HTTPS + Personal Access Token (PAT) :
  - Créer un PAT avec scope `repo`.
  - Si vous utilisez le PAT dans une URL, ne laissez jamais le token dans l'historique et ne le partagez pas.
  - Préférer un credential helper plutôt que d'insérer le token directement dans l'URL.

NE JAMAIS partager la clé privée (~/.ssh/id_*) ni le PAT publiquement.

---

## 4. Cloner le projet
Par SSH (recommandé si clé SSH configurée) :
```bash
git clone git@github.com:nicolemachino/autocaster.git
cd autocaster
```
Par HTTPS (interactive — Git vous demandera vos identifiants / token) :
```bash
git clone https://github.com/nicolemachino/autocaster.git
cd autocaster
```
Par HTTPS avec PAT (éviter si possible — n'exposez pas le token) :
```bash
git clone https://<TOKEN>@github.com/nicolemachino/autocaster.git
cd autocaster
```

---

## 5. Installer les dépendances
Depuis la racine du projet :
```bash
npm install
```
Si le projet utilise yarn ou pnpm :
```bash
yarn install
# ou
pnpm install
```
Consultez `package.json` pour les scripts disponibles (`build`, `start`, `dev`, ...).

---

## 6. Construire (build)
Commande typique :
```bash
npm run build
```
Si aucun script `build` n'existe, suivez les indications spécifiques dans `package.json` ou la documentation du projet.

---

## 7. Lancer l'application
Mode production :
```bash
npm start
# ou
npm run start
```
Mode développement :
```bash
npm run dev
```
Vérifier les scripts disponibles :
```bash
cat package.json | jq '.scripts'
# ou simplement ouvrir package.json
```

---

## 8. Exécution en production (options recommandées)
- Avec pm2 (process manager) :
```bash
npm install -g pm2
pm2 start npm --name autocaster -- start
pm2 save
pm2 startup
```
- Avec systemd (exemple `/etc/systemd/system/autocaster.service`) :
```
[Unit]
Description=Autocaster
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/chemin/vers/autocaster
ExecStart=/usr/bin/npm start
Restart=on-failure
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```
Puis :
```bash
sudo systemctl daemon-reload
sudo systemctl enable autocaster
sudo systemctl start autocaster
```
- Docker : si un Dockerfile est fourni, préférez des conteneurs immuables pour la production.

---

## 9. Mise à jour simple (pull + rebuild)
Dans le répertoire du projet :
```bash
cd /chemin/vers/autocaster
git fetch origin
# se positionner sur la branche de production (ex: main)
git checkout main
git pull origin main

# si package.json a changé
npm install

# rebuild si nécessaire
npm run build

# redémarrer le process manager
# pm2 :
pm2 restart autocaster

# systemd :
sudo systemctl restart autocaster
```

---

## 10. Dépannage rapide
- Erreurs `npm install` :
```bash
rm -rf node_modules package-lock.json
npm install
```
- Version Node incompatible : utiliser nvm pour installer la version correcte.
- Problèmes d'accès au dépôt : vérifier que la clé SSH publique est bien ajoutée au compte GitHub ou que le PAT a le scope `repo`.
- Logs :
  - pm2 : `pm2 logs autocaster`
  - systemd : `journalctl -u autocaster -f`
- Vérifier l'état Git :
```bash
git status
git remote -v
git branch --show-current
```

---