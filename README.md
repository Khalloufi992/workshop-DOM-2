# 🎨 Interactive Color Changer

## 📌 Description

Ce projet est une application web interactive réalisée avec **HTML**, **CSS** et **JavaScript**.

L'objectif de ce checkpoint est de pratiquer la manipulation du **DOM (Document Object Model)** et la gestion des événements JavaScript.

L'utilisateur peut cliquer sur un bouton afin de générer une nouvelle couleur aléatoire qui sera appliquée dynamiquement à une boîte colorée.

---

## ✨ Fonctionnalités

* 🎨 Affichage d'une boîte avec une couleur par défaut.
* 🔘 Bouton interactif permettant de changer la couleur.
* 🌈 Génération automatique de couleurs aléatoires.
* ⚡ Modification dynamique du style grâce au JavaScript DOM.
* 📱 Interface simple et responsive.

---

## 🛠️ Technologies utilisées

* HTML5
* CSS3
* JavaScript (DOM Manipulation)

---

## 📁 Structure du projet

```text
workshop-DOM-2/
│── index.html
│── style.css
│── script.js
└── README.md
```

---

## 🚀 Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/Khalloufi992/workshop-DOM-2.git
```

### 2. Accéder au dossier du projet

```bash
cd workshop-DOM-2
```

### 3. Lancer le projet

Ouvrir simplement le fichier :

```text
index.html
```

dans un navigateur web.

Aucune installation ou dépendance supplémentaire n'est nécessaire.

---

## 📖 Fonctionnement

### HTML

La structure HTML contient :

* Un conteneur principal.
* Un titre **"Color Changer"**.
* Une boîte avec l'identifiant `color-box`.
* Un bouton avec l'identifiant `change-color-btn`.

### CSS

Le fichier CSS permet de :

* Centrer le contenu.
* Donner une taille et une couleur initiale à la boîte.
* Styliser le bouton pour améliorer l'expérience utilisateur.

### JavaScript

Le script JavaScript :

* Attend le chargement complet du DOM avec `DOMContentLoaded`.
* Sélectionne les éléments HTML avec `getElementById()`.
* Génère une couleur aléatoire avec la fonction `getRandomColor()`.
* Ajoute un événement `click` au bouton.
* Change la couleur de la boîte dynamiquement.

---

## 🧠 Concepts JavaScript utilisés

* DOM Manipulation
* `DOMContentLoaded`
* `document.getElementById()`
* `addEventListener()`
* Functions
* Random values generation
* Modification des styles CSS avec JavaScript

---

## 🎯 Objectifs pédagogiques

Ce projet permet de comprendre :

* Comment JavaScript interagit avec une page HTML.
* Comment utiliser les événements utilisateur.
* Comment modifier les propriétés CSS dynamiquement.
* Comment créer des interactions simples dans une page web.

---

## 📸 Aperçu

L'utilisateur voit une boîte colorée et peut changer sa couleur en cliquant sur le bouton **"Change Color"**. Chaque clic génère une nouvelle couleur aléatoire.

---

## 👨‍💻 Auteur

**Anouar Khalloufi**

* GitHub : https://github.com/Khalloufi992
* Projet : https://github.com/Khalloufi992/workshop-DOM-2

---

## 📄 Licence

Ce projet a été réalisé dans le cadre d'un exercice d'apprentissage JavaScript et DOM.
