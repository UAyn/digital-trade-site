# Digital Trade Services

Site web professionnel pour Digital Trade Services - Service de commerce digital et formation d'agents.

## Structure du projet

- `index.html` - Page d'accueil principale
- `agent.html` - Formulaire pour devenir agent
- `merci.html` - Page de confirmation après soumission
- `logo.jpeg` - Logo du site (à ajouter)

## Configuration locale

1. Clonez le dépôt :
```bash
git clone https://github.com/VOTRE_USERNAME/digital-trade-site.git
cd digital-trade-site
```

2. Ouvrez `index.html` dans votre navigateur

## Déploiement sur GitHub Pages

1. **Créez un compte GitHub** si vous n'en avez pas : https://github.com

2. **Créez un nouveau dépôt public** nommé `digital-trade-site`

3. **Poussez vos fichiers** :
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/digital-trade-site.git
git push -u origin main
```

4. **Activez GitHub Pages** :
   - Allez dans **Settings** du dépôt
   - Descendez jusqu'à **Pages**
   - Sélectionnez **main** comme branche source
   - Votre site sera en ligne à : `https://VOTRE_USERNAME.github.io/digital-trade-site`

## Configuration du formulaire

Le formulaire utilise Formspree pour recevoir les demandes des agents :

1. Allez sur https://formspree.io
2. Créez un compte (gratuit)
3. Cliquez sur "New Form"
4. Entrez votre email : `abiodounayenon@gmail.com`
5. Copiez l'ID du formulaire (ex: `xpwzabcd`)
6. Remplacez `YOUR_FORM_ID` dans `agent.html` (ligne ~127) par cet ID

## Points clés

- ✅ Design responsive mobile-first
- ✅ Animations fluides
- ✅ Formulaire avec validation côté client
- ✅ WhatsApp intégré
- ✅ Réseaux sociaux

## Contact

- Email : ulrichayenon@gmail.com
- WhatsApp : +229 94 26 56 66

---
**Année** : 2025 | **Licence** : MIT
