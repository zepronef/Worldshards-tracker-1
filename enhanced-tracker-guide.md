# WorldShards Farm Tracker - Version Améliorée

## 🚀 Nouvelles Fonctionnalités

### 1. 🌟 Code Créateur NAVRIIX
- **Bannière proéminente** en haut de l'application
- **Message** : "🌟 Soutenez le développement ! Utilisez mon code créateur: NAVRIIX 🌟"
- **Bouton stylisé** "Utiliser le code" avec effets glow gaming
- **Possibilité de fermer** temporairement la bannière (petite croix)

### 2. 📊 Statistiques par Joueur
- **Sélecteur "Afficher les statistiques pour :"** au-dessus des cartes de stats
- **Options disponibles** :
  - "Tous les joueurs" (vue globale)
  - Chaque joueur individuellement (PlayerOne, PlayerTwo, etc.)
- **Recalcul automatique** : toutes les statistiques se mettent à jour instantanément
- **Cartes affectées** : Total Sessions, Total Charges, Total Tokens, Luck Moyenne, Tokens par Charge, Min-Max Luck

### 3. 🛡️ Système d'Administration
- **Identifiants requis** :
  - **Nom d'utilisateur** : `admin`
  - **Mot de passe** : `worldshards2025`
- **Protection des suppressions** : toute tentative de suppression affiche une modale de connexion
- **Badge Admin Mode** : apparaît dans le header une fois connecté
- **Session admin** : reste actif pendant toute la session navigateur
- **Déconnexion admin** : bouton dans le header pour se déconnecter

## 📁 Structure des Fichiers

```
worldshards-tracker-enhanced/
├── index.html          # Interface principale avec nouvelles fonctionnalités
├── style.css           # Styles CSS gaming avec nouveaux composants
├── app.js             # Logique JavaScript étendue
└── README.md          # Ce fichier de documentation
```

## 🎯 Instructions d'Utilisation

### Utilisation Standard
1. **Ajouter des sessions** via le formulaire comme avant
2. **Choisir un joueur** dans le sélecteur pour voir ses statistiques individuelles
3. **Naviguer** entre les onglets pour analyses et prédictions
4. **Exporter** les données en CSV

### Mode Administrateur
1. **Cliquer sur "Supprimer"** dans le tableau des sessions
2. **Saisir les identifiants** dans la modale :
   - Username: `admin`
   - Password: `worldshards2025`
3. **Validation** : le badge "Mode Admin" apparaît dans le header
4. **Suppression autorisée** : les boutons de suppression fonctionnent normalement
5. **Déconnexion** : cliquer sur "Déconnexion" dans le header

### Code Créateur
1. **Bannière visible** automatiquement en haut de l'application
2. **Cliquer "Utiliser le code"** (lien configurable dans le code)
3. **Fermer temporairement** avec la croix (réapparaît au rechargement)

## 🛠️ Déploiement GitHub Pages

### Méthode rapide
1. **Fork/Clone** votre repository existant
2. **Remplacer** les fichiers `index.html`, `style.css`, `app.js` par les nouveaux
3. **Commit & Push** les modifications
4. GitHub Pages se met à jour automatiquement

### Nouveau repository
```bash
git clone https://github.com/VOTRE_USERNAME/worldshards-tracker-enhanced.git
cd worldshards-tracker-enhanced
# Ajouter les nouveaux fichiers
git add .
git commit -m "Version améliorée avec système admin et code créateur"
git push origin main
```

### Activation GitHub Pages
1. **Settings** → **Pages**
2. **Source** : Deploy from a branch
3. **Branch** : main / (root)
4. **URL disponible** : `https://VOTRE_USERNAME.github.io/worldshards-tracker-enhanced/`

## 🎨 Personnalisation

### Modifier le Code Créateur
Dans `app.js`, ligne ~15 :
```javascript
this.creatorConfig = {
    code: 'NAVRIIX',                    // Votre code
    buttonUrl: 'VOTRE_LIEN_ICI',       // URL de votre code créateur
    message: 'Votre message custom'     // Message personnalisé
};
```

### Modifier les Identifiants Admin
Dans `app.js`, ligne ~10 :
```javascript
this.adminCredentials = { 
    username: 'votre_admin', 
    password: 'votre_password' 
};
```

### Ajouter des Joueurs dans le Sélecteur
Le sélecteur se met à jour automatiquement basé sur les joueurs présents dans les sessions enregistrées.

## ⚡ Fonctionnalités Techniques

### Sélecteur de Statistiques
```javascript
// Calcul automatique des stats par joueur
function updateStatsForPlayer(playerName) {
    const filteredSessions = playerName === 'all' ? 
        this.sessions : 
        this.sessions.filter(s => s.player === playerName);
    
    // Mise à jour des 6 cartes statistiques
}
```

### Protection Admin
```javascript
// Validation sécurisée
function attemptDelete(sessionId) {
    if (!this.isAdminLoggedIn) {
        this.showAdminModal(sessionId);
        return false;
    }
    this.deleteSession(sessionId);
}
```

### Bannière Code Créateur
- **Stockage local** : mémorise si fermée temporairement
- **Responsive** : s'adapte aux écrans mobiles
- **Effets gaming** : glow et animations cohérentes

## 🔧 Compatibilité
- **Navigateurs** : Chrome, Firefox, Safari, Edge (versions récentes)
- **Responsive** : Mobile, Tablet, Desktop
- **Stockage** : Local Storage (pas de base de données requise)
- **Charts** : Chart.js via CDN (connexion internet requise)

## 📊 Données d'Exemple
L'application inclut les sessions d'exemple suivantes pour test :
- **PlayerOne** : 2 sessions (Large 75 luck, Very Large 120 luck)
- **PlayerTwo** : 2 sessions (Small 50 luck, Medium 65 luck)  
- **PlayerThree** : 1 session (Medium 100 luck)

## 🔒 Sécurité
- **Authentification côté client** : pour usage personnel/communautaire
- **Pas de données sensibles** : stockage local uniquement
- **Session admin temporaire** : se reset au rechargement de page

## 🆘 Dépannage

### La bannière ne s'affiche pas
- Vérifiez que `creatorBanner` n'est pas dans le localStorage comme "hidden"
- Rechargez la page

### Les statistiques ne se mettent pas à jour
- Vérifiez la console pour erreurs JavaScript
- Assurez-vous que les sessions contiennent des données valides

### Le mode admin ne fonctionne pas
- Vérifiez les identifiants : `admin` / `worldshards2025` (sensible à la casse)
- Regardez si le badge "Mode Admin" apparaît dans le header

### Les graphiques sont vides
- Chart.js nécessite une connexion internet (chargé via CDN)
- Ajoutez des sessions d'exemple via le formulaire

## 🎮 Spécificités Gaming
- **Palette WorldShards** : bleus profonds, verts lumineux, touches dorées
- **Effets glow** : borders lumineux et animations subtiles
- **Thème sombre** : optimisé pour les sessions de gaming longues
- **Transitions fluides** : 0.3s ease sur toutes les interactions

---

**Version** : 2.0 Enhanced  
**Basé sur** : WorldShards Farm Tracker Original  
**Code Créateur** : NAVRIIX  
**Développé pour** : Communauté WorldShards