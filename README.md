# 30 MIN

Programme d'entraînement : perdre du gras en gardant le muscle.
Cinq séances de 30 minutes en semaine, une séance longue le week-end.

Application web autonome : un seul fichier HTML, aucune dépendance, fonctionne hors-ligne une fois ouverte.

---

## 1. Mettre en ligne

**Créer le dépôt**

1. github.com, connecté en `nonotoss` → bouton **+** en haut à droite → **New repository**
2. *Repository name* : `min30-hzntd5`
3. Laisser la description vide
4. Cocher **Public**
5. Ne rien cocher d'autre (ni README, ni .gitignore, ni licence)
6. **Create repository**

**Envoyer les fichiers**

7. Dans le bandeau bleu : lien **« téléchargez un fichier existant »**
8. Glisser les **10 fichiers** d'un coup :

```
index.html          manifest.json       sw.js
robots.txt          README.md           favicon.png
icon-192.png        icon-512.png        icon-maskable-512.png
apple-touch-icon.png
```

9. **Commit changes**

**Activer Pages**

10. Onglet **Paramètres** → menu de gauche, **Pages**
11. *Source* : **Deploy from a branch** · *Branch* : **main** · dossier **/ (root)** → **Save**
12. Attendre 2 à 3 minutes (suivre dans l'onglet **Actes**), puis ouvrir :

```
https://nonotoss.github.io/min30-hzntd5/
```

---

## 2. Installer sur le téléphone

**Android (Chrome)** — ouvrir l'adresse → menu **⋮** → **Ajouter à l'écran d'accueil** → **Installer**

**iPhone (Safari uniquement)** — ouvrir l'adresse dans Safari → bouton **Partager** → **Sur l'écran d'accueil** → **Ajouter**

L'icône 30 MIN apparaît sur l'écran d'accueil, l'app s'ouvre en plein écran.

---

## 3. Accès

Pas de mot de passe : l'application s'ouvre directement.
L'adresse n'est pas devinable et le site est exclu des moteurs de recherche (`robots.txt` + balise `noindex`). Aucune donnée personnelle n'est publiée.

---

## 4. Bon à savoir

- **Les données restent sur le téléphone.** Cases cochées, charges notées, poids et tour de taille sont enregistrés localement dans le navigateur.
- **Sauvegarde** : onglet **Suivi**, section *Tes données* → **Exporter** enregistre un fichier `.json`, **Restaurer** le recharge, **Copier** sert de secours.
- **Ne pas « effacer les données du site »** dans les réglages du navigateur.
- **Hors-ligne** : après la première ouverture, l'app fonctionne sans réseau. Les vidéos YouTube ont besoin de connexion.
- **Mettre à jour** : remplacer `index.html` dans le dépôt, puis incrémenter le numéro dans la première ligne de `sw.js` (`min30-v1` → `min30-v2`). Sans ça, l'ancienne version peut rester en cache.

---

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | l'application entière : séances, vidéos, suivi |
| `manifest.json` | nom, couleurs et icônes pour l'installation |
| `sw.js` | cache hors-ligne |
| `icon-*.png` | logo 30 MIN aux différentes tailles |
| `apple-touch-icon.png` | icône iPhone / iPad |
| `favicon.png` | icône d'onglet |
| `robots.txt` | exclut le site des moteurs de recherche |
