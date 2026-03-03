# 🌟 STAR CATCHER — Jeu 3D

> Un jeu d'arcade 3D coloré et sonore, conçu pour les enfants et les familles.

---

## 📋 Description

**Star Catcher** est un jeu de navigateur entièrement en HTML, CSS et JavaScript (Three.js).  
Le joueur pilote un vaisseau spatial 3D et doit attraper un maximum d'étoiles dorées tout en évitant les bombes et les météorites. Le jeu devient progressivement plus difficile à chaque niveau.

---

## 🚀 Démarrage rapide

Aucune installation requise. Il suffit d'ouvrir le fichier dans un navigateur :

```bash
# Double-clic sur le fichier, ou :
open jeu-kids-3d.html
```

> ⚠️ Pour les sons, le navigateur doit autoriser l'audio. Un clic sur **"JOUER !"** déclenche le moteur audio automatiquement.

---

## 🎮 Comment jouer

| Action | Contrôle |
|--------|----------|
| Déplacer le vaisseau | Bouger la souris |
| Sur mobile | Glisser le doigt |
| Démarrer / Rejouer | Clic sur le bouton |

### Règles

- ⭐ **Étoile dorée** → +10 points (multiplié par le combo actif)
- 💣 **Bombe noire** → -1 vie + explosion
- 🔴 **Météorite orange** → -1 vie + explosion
- ❤️ **3 vies** au total — Game Over si toutes perdues

### Système de Combo

Attraper plusieurs étoiles à la suite sans prendre de dégâts active un **multiplicateur de points** :

```
x1 → x2 → x3 → ... → xN
10 pts → 20 pts → 30 pts → ...
```

Le compteur de combo se réinitialise si une étoile tombe hors écran ou si le joueur est touché.

---

## 📈 Progression des niveaux

Un nouveau niveau est atteint toutes les **10 secondes** de jeu actif.

| Niveau | Vitesse | Fréquence d'apparition |
|--------|---------|------------------------|
| 1 | Lente | Toutes les 80 frames |
| 2 | Modérée | Toutes les 75 frames |
| 5 | Rapide | Toutes les 55 frames |
| 10+ | Très rapide | Toutes les 30 frames (min) |

---

## 🔊 Sons

Tous les sons sont générés en temps réel via l'**API Web Audio** (aucun fichier audio externe) :

| Événement | Son |
|-----------|-----|
| Attraper une étoile | Montée de 3 notes |
| Collision bombe/météorite | Son grave percutant |
| Combo activé | Accord rapide ascendant |
| Passage de niveau | Fanfare 4 notes |
| Game Over | Descente chromatique |
| Musique de fond | Boucle mélodique légère |

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|-------------|------|
| **HTML5** | Structure et canvas |
| **CSS3** | Interface, animations, polices |
| **JavaScript (ES6+)** | Logique de jeu |
| **Three.js r128** | Moteur 3D (scène, géométries, lumières, particules) |
| **Web Audio API** | Génération de sons procédurale |
| **Google Fonts** | Fredoka One + Nunito |

---

## 🎨 Fonctionnalités visuelles 3D

- Vaisseau spatial 3D animé avec flammes de propulsion (particules)
- Étoiles, bombes et météorites en objets 3D avec rotation
- Système de particules pour les explosions (30 éclats par impact)
- Ciel étoilé 3D (2 000 points en rotation)
- Lumières dynamiques colorées animées
- Brouillard exponentiel pour la profondeur
- Effets de brillance (`emissive`) sur les matériaux

---

## 📁 Structure du projet

```
jeu-kids-3d.html       ← Fichier unique, tout-en-un
README.md              ← Ce fichier
```

Le jeu est entièrement contenu dans **un seul fichier HTML** (< 500 lignes).  
Three.js est chargé depuis un CDN (cdnjs.cloudflare.com).

---

## 🌐 Compatibilité navigateurs

| Navigateur | Support |
|------------|---------|
| Chrome 90+ | ✅ Complet |
| Firefox 88+ | ✅ Complet |
| Safari 14+ | ✅ Complet |
| Edge 90+ | ✅ Complet |
| Mobile (iOS/Android) | ✅ Tactile supporté |

> Une connexion Internet est nécessaire au premier chargement pour Three.js et les polices Google.

---

## 👶 Public cible

- **Âge recommandé** : 5 ans et plus
- Aucune violence, aucun contenu inapproprié
- Interface colorée et lisible
- Sons doux et encourageants
- Difficulté progressive adaptée aux débutants

---

## 📄 Licence

Projet libre d'utilisation à des fins éducatives et personnelles.  
Three.js est sous licence MIT — [three.js license](https://github.com/mrdoob/three.js/blob/dev/LICENSE)# Jeu-kids-3d
# Jeu-kids-3d
