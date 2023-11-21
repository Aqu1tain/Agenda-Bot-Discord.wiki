### **Installation et Configuration**

Bienvenue dans la section dédiée à l'installation et à la configuration d'AgendaBotV2. Suivez les étapes ci-dessous pour préparer votre bot et votre serveur Discord.

1. **Installation des Dépendances**
   - Assurez-vous d'avoir Python installé sur votre machine.
   - Exécutez la commande suivante pour installer les dépendances : `pip install -r requirements.txt`

2. **Configuration du Fichier `config.yaml`**
   - Ouvrez le fichier `config.yaml` dans un éditeur de texte.
   - Remplissez les champs nécessaires, tels que le token Discord et l'ID du canal.

3. **Création d'un Bot Discord et Obtention du Token**
   - Rendez-vous sur le [portail des développeurs Discord](https://discord.com/developers/applications).
   - Créez une nouvelle application et un bot associé.
   - Copiez le token du bot et collez-le dans le fichier `config.yaml`.

4. **Configuration du Fichier `calendar.ics`**
   - Placez votre fichier de calendrier au format `.ics` dans le répertoire `config`.
   - Assurez-vous que le chemin absolu vers le fichier est correctement défini dans `CALENDAR_PATH` de `mainloop.py`.
