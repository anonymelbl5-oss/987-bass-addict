# 987 Bass Addict

Atelier de calcul et de modélisation 3D de caissons de basses pour la sono auto.

Le site est protégé par mot de passe : `index.html` contient la page chiffrée (AES-256-GCM, clé dérivée par PBKDF2-SHA256, 600 000 itérations), déchiffrée dans le navigateur une fois le mot de passe saisi. Sans le mot de passe, le code de la page n'est pas lisible.

Version publique de l'artefact « 987 Bass Addict » (version 1797758696-3088), **sans l'espace pro** : le bouton « Espace pro », le bouton « Faire le devis officiel dans l'espace pro » et tout le code de l'espace pro sont retirés avant le chiffrement. Seules les balises repères `<style id="pro-css">` et `<script id="pro-js">` restent, vides.

- `img/` : photos des produits ; `img/t/` : miniatures recalculées à partir de ces photos.
- `vendor/` : Three.js r128 et jsPDF 2.5.1 (licences MIT incluses), servis par le site au lieu de cdnjs.
