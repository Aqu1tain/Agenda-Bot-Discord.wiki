### **Structure du Projet**

Bienvenue sur la page consacrée à la structure du projet AgendaBotV2. Découvrez ci-dessous les fichiers principaux qui composent ce projet.

1. **`mainloop.py`**
   - Le fichier principal du bot qui contient la fonction `mainloop()` pour exécuter le bot.

2. **`keepalive.py`**
   - Assure le maintien de la connexion du bot en utilisant UptimeRobot.

3. **`loader.py`**
   - Gère le chargement des configurations depuis le fichier `config.json`.

4. **`README.md`**
   - Fichier Markdown contenant la documentation du projet.

5. **`requirements.txt`**
   - Liste des dépendances Python nécessaires au projet.

6. **`translater.py`**
   - Gère la traduction des textes du bot en différentes langues.

7. **`/config/calendar.ics`**
   - Fichier au format `.ics` contenant le calendrier des cours.

8. **`/config/config.json`**
   - Fichier JSON pour stocker les configurations du bot.

9. **`/config/translate_file.json`**
    - Fichier JSON pour stocker les traductions du bot.

---

#### Page "mainloop.py"

```markdown
### **`mainloop.py`**

Le fichier `mainloop.py` est le fichier principal du bot AgendaBotV2. Il contient la fonction `mainloop()` qui est responsable de l'exécution du bot. Voici un aperçu des principales fonctionnalités :

- Chargement de la configuration.
- Initialisation du bot Discord.
- Définition des commandes Discord.
- Exécution du bot.

---

#### Page "keepalive.py"

```markdown
### **`keepalive.py`**

Le fichier `keepalive.py` assure le maintien de la connexion du bot en utilisant UptimeRobot. Il utilise une fonction de gardien d'éveil pour éviter que le bot ne se déconnecte inopinément.

---

#### Page "loader.py"

```markdown
### **`loader.py`**

Le fichier `loader.py` gère le chargement des configurations depuis le fichier `config.yaml`. Il fournit également des fonctions pour récupérer les données nécessaires, comme le token Discord et l'ID du canal.

---

#### Page "README.md"

```markdown
### **`README.md`**

Le fichier `README.md` est un fichier Markdown contenant la documentation du projet. Il fournit des informations sur l'installation, la configuration et l'utilisation du bot.

---

#### Page "requirements.txt"

```markdown
### **`requirements.txt`**

Le fichier `requirements.txt` liste toutes les dépendances Python nécessaires au projet. Ces dépendances peuvent être installées en utilisant la commande `pip install -r requirements.txt`.

---

#### Page "translater.py"

```markdown
### **`translater.py`**

Le fichier `translater.py` est responsable de la traduction des textes du bot en différentes langues. Il permet d'ajouter et de gérer des fichiers de traduction pour prendre en charge plusieurs langues.

---

#### Page "calendar.ics"

```markdown
### **`/config/calendar.ics`**

Le fichier `calendar.ics` est un fichier au format `.ics` qui contient les informations sur les cours. Il est utilisé par le bot pour récupérer les données des cours et les afficher sur demande.

---

#### Page "/config/config.json"

```markdown
### **`/config/config.json`**

Le fichier `config.json` est un fichier JSON qui stocke les configurations du bot. Il peut contenir des paramètres tels que le préfixe de commande, les rôles autorisés, etc.

---

#### Page "/config/translate_file.json"

```markdown
### **`/config/translate_file.json`**

Le fichier `translate_file.json` est un fichier JSON qui stocke les traductions utilisées par le fichier `translater.py`. Chaque fichier représente une langue différente prise en charge par le bot.