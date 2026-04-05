# Claude Gauge

**Suivez l'utilisation de votre forfait Claude directement depuis la barre de menu macOS.**

Si vous utilisez Claude au quotidien avec un forfait Pro ou Max, vous connaissez la page "Limites d'utilisation" qui indique votre consommation. Claude Gauge reprend ces informations et les affiche en permanence dans votre barre de menu, sans avoir a ouvrir le navigateur.

---

## Ce que fait Claude Gauge

L'outil affiche dans la barre de menu macOS :

- Le pourcentage d'utilisation de votre forfait
- Le temps restant avant reinitialisation
- Le niveau de votre forfait (ex: Max 5x)

Le tout avec une icone Claude minimaliste et un rafraichissement automatique toutes les 2 minutes.

```
Utilisation : 90%
Reinitialisation : 1h 38min
Forfait : Max (5x)
```

---

## Prerequis

- macOS 12 ou plus recent
- Python 3 (inclus avec les Xcode Command Line Tools)
- Un compte Claude avec un forfait actif

---

## Installation en 3 etapes

### 1. Telecharger le projet

Rendez-vous sur la page du depot : [github.com/jesuisrodj/claude-gauge](https://github.com/jesuisrodj/claude-gauge)

Cliquez sur **Code > Download ZIP**, puis decompressez l'archive.

### 2. Lancer l'installeur

Double-cliquez sur le fichier `Installer Claude Gauge.command`.

Si macOS bloque le fichier, faites un **clic droit > Ouvrir**.

L'installeur va automatiquement :
- Verifier que Python 3 est installe
- Installer la dependance `rumps` (librairie pour la barre de menu)
- Copier l'application dans `~/.claude-gauge/`
- Configurer le demarrage automatique au login

### 3. Configurer la session

Au premier lancement, la jauge affiche `-- ` dans la barre de menu.

Cliquez dessus, puis allez dans **Parametrage > Configurer la session...** et collez votre cle de session.

Pour obtenir votre cle :
1. Ouvrez [claude.ai](https://claude.ai) dans votre navigateur
2. Ouvrez les outils developpeur (F12)
3. Allez dans **Application > Cookies > claude.ai**
4. Copiez la valeur du cookie `sessionKey`

L'application tente aussi de detecter automatiquement la session depuis l'app Claude Desktop si elle est installee.

---

## Fonctionnement technique

Claude Gauge est ecrit en Python 3 et utilise :

- **rumps** : librairie Python pour creer des applications dans la barre de menu macOS
- **PyObjC / AppKit** : pour dessiner l'icone Claude native (etoile a 4 branches) qui s'adapte automatiquement au mode clair/sombre
- **API interne claude.ai** : l'outil interroge les memes endpoints que l'app web pour recuperer les donnees d'usage
- **LaunchAgent** : un fichier plist pour le demarrage automatique au login macOS

L'application tourne en tache de fond et consomme tres peu de ressources. Elle se rafraichit toutes les 2 minutes.

---

## Desinstallation

Cliquez sur la jauge dans la barre de menu, puis **Parametrage > Desinstaller...**

L'outil supprimera automatiquement l'application, le LaunchAgent et la configuration.

---

## Licence

MIT — libre d'utilisation, modification et redistribution.

---

*Projet open-source disponible sur [GitHub](https://github.com/jesuisrodj/claude-gauge).*