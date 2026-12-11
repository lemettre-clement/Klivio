# Klivio – Version HTML / CSS
 
Page d'accueil de **Klivio**, une plateforme de formations en ligne sur le développement personnel (prise de parole, gestion du stress, gestion du temps, leadership…).
 
Cette version est une intégration **HTML / CSS** fidèle à la maquette fournie, réalisée sans framework.
 
---
 
## 🔗 Voir le site en ligne
 
👉 **https://lemettre-clement.github.io/Klivio/**
 
---
 
## 🧩 Sections de la page
 
- **Header** : logo, lien vers les formations, barre de recherche, boutons Connexion / Inscription, menu burger sur mobile
- **Hero** : titre principal, slogan et bouton d'appel à l'action
- **Formations populaires** et **formations récentes** : cartes avec image, prix, formateur, note et description
- **Avis clients** : témoignages avec photo et note
- **Les avantages Klivio**
- **Créez vos formations avec Klivio** : section dédiée aux formateurs
- **À propos de Klivio**
- **Formulaire de contact**
- **Footer** : mentions légales, coordonnées, réseaux sociaux
 
---
 
## 📁 Structure
 
```
.
├── src/          # Images et icônes du site
├── index.html    # Structure de la page
├── style.css     # Styles desktop
├── media.css     # Adaptations tablette et mobile (< 1024 px)
└── README.md
```
 
---
 
## 🛠️ Technologies
 
- HTML5
- CSS3 (Flexbox, media queries)
- Police **Montserrat** via Google Fonts
- Déploiement avec **GitHub Pages**
 
---
 
## ✅ Bonnes pratiques appliquées
 
**HTML et SEO**
- Balises sémantiques : `header`, `nav`, `main`, `section`, `footer`
- Hiérarchie des titres respectée (`h1` → `h2` → `h3`)
- Attribut `alt` sur toutes les images
- Balises `<title>` et `<meta name="description">` renseignées
- Code validé avec le [validateur W3C](https://validator.w3.org/)
 
**CSS**
- Feuilles de style externes uniquement (aucun style inline)
- Mise en page avec Flexbox
- Couleurs, typographie et espacements cohérents sur toute la page
 
**Responsive**
- Version desktop et version mobile / tablette (point de rupture à 1024 px)
- Menu burger sur petits écrans, réalisé en HTML/CSS avec `<details>` (sans JavaScript)
- Images et tailles de police adaptées à chaque écran
 
**Accessibilité**
- Contrastes vérifiés avec [WAVE](https://wave.webaim.org/)
- Navigation au clavier fonctionnelle
- Champs du formulaire et de recherche avec `aria-label`
 
---
 
## ▶️ Lancer le projet en local
 
Aucune installation nécessaire : il suffit d'ouvrir `index.html` dans un navigateur.
 
---
 
## 👤 Auteur
 
**Clément Lemettre** – Epitech
 