# Macro-Spam-Keyboard_py
Macro Studio: a Python/Tkinter keyboard macro tool. Spam any key at a custom CPS, toggle or hold modes, multiple macros in a table, floating overlay, glass-style UI with EN/FR language switch. By Volcoco.

🇬🇧 English · [🇫🇷 Français](#-français)

---

## 🇬🇧 English

### Features

- Macro table: add as many macros as you want, each with its own trigger key, spammed key, CPS (1–2000) and mode
- A key can spam itself (for example `R` → `R`)
- **Toggle** mode (press once to start, press again to stop) or **Hold** mode (spams while the key is held)
- Master switch to enable / disable all macros, and a global CPS to set every macro at once
- Floating, draggable overlay that shows the status and the counter
- Adjustable interface opacity (the background image stays untouched)
- English / French language switch (English by default)
- All settings are saved automatically

### Installation

1. Download `macro-setup.exe` from the [latest release](https://github.com/Volcanplasma/Macro-Spam-Keyboard_py/releases/latest).
2. Run `macro-setup.exe` and follow the installation wizard.
3. Launch **Macro Studio** from your Start menu or desktop shortcut.

> Windows SmartScreen or your antivirus may show a warning because the app is not code-signed and listens to the keyboard. If you want to check what it does, the full source code is available (see below).

### Usage

1. Open the **Keys & Macros** tab.
2. Click a key cell, then press the key you want (press `Esc` to cancel).
3. Set the CPS and the mode for each row, then switch the macro on.
4. Press your trigger key in-game or anywhere else to start / stop the macro.

### Source code

Want to read, modify or build it yourself? **The source code is in `macro-source.zip`.**

To run it from the source, install Python 3, then:

```
pip install pynput pillow opencv-python numpy mss
python main.py
```

Keep the images (`2691193.jpg`, `logo_app_transparent.png`, `logo_app_windows.ico`) in the same folder as `main.py`. `opencv-python`, `numpy` and `mss` are only needed for the BF Glitch tab.

### Disclaimer

Use this tool responsibly. Many online games forbid macros and may ban accounts that use them. Check the rules of the game before using it, you are the only one responsible for how you use it.

---

## 🇫🇷 Français

### Fonctionnalités

- Tableau de macros : ajoute autant de macros que tu veux, chacune avec sa touche d'activation, sa touche spammée, ses CPS (1 à 2000) et son mode
- Une touche peut se spammer elle-même (par exemple `R` → `R`)
- Mode **Bascule** (un appui pour démarrer, un autre pour arrêter) ou mode **Maintenir** (spam tant que la touche est enfoncée)
- Interrupteur général pour activer / désactiver toutes les macros, et CPS global pour régler toutes les macros d'un coup
- Overlay flottant et déplaçable qui affiche le statut et le compteur
- Opacité de l'interface réglable (l'image de fond reste intacte)
- Bouton de langue EN / FR (anglais par défaut)
- Tous les réglages sont sauvegardés automatiquement

### Installation

1. Télécharge `macro-setup.exe` depuis la [dernière release](https://github.com/Volcanplasma/Macro-Spam-Keyboard_py/releases/latest).
2. Lance `macro-setup.exe` et suis l'assistant d'installation.
3. Démarre **Macro Studio** depuis le menu Démarrer ou le raccourci créé.

> Windows SmartScreen ou ton antivirus peut afficher un avertissement, car l'application n'est pas signée et surveille le clavier. Si tu veux vérifier ce qu'elle fait, le code source complet est disponible (voir ci-dessous).

### Utilisation

1. Ouvre l'onglet **Touches & Macros**.
2. Clique sur une case de touche, puis appuie sur la touche voulue (`Échap` pour annuler).
3. Règle les CPS et le mode de chaque ligne, puis active la macro.
4. Appuie sur ta touche d'activation en jeu ou ailleurs pour démarrer / arrêter la macro.

### Code source

Tu veux lire, modifier ou compiler le projet toi-même ? **Le code source se trouve dans `macro-source.zip`.**

Pour le lancer depuis les sources, installe Python 3, puis :

```
pip install pynput pillow opencv-python numpy mss
python main.py
```

Garde les images (`2691193.jpg`, `logo_app_transparent.png`, `logo_app_windows.ico`) dans le même dossier que `main.py`. `opencv-python`, `numpy` et `mss` ne servent qu'à l'onglet BF Glitch.

### Avertissement

Utilise cet outil de façon responsable. Beaucoup de jeux en ligne interdisent les macros et peuvent bannir les comptes qui les utilisent. Vérifie les règles du jeu avant de l'utiliser : tu es seul responsable de ton usage.

---

Made with ❤️ by **Volcoco**
