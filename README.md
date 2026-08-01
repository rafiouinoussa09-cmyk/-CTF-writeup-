OverTheWire Bandit — Writeup (Level 0 → 17)
Solutions et explications pour les niveaux 0 à 17 du wargame Bandit d'OverTheWire.
⚠️ Par convention dans la communauté OTW, les mots de passe ne sont pas publiés en clair. Ils sont remplacés ici par <password> — libre à toi de les retrouver toi-même en suivant les étapes.
Connexion générale
Bash
où N est le numéro du niveau courant.
Level 0 → 1
Objectif : se connecter en SSH pour la première fois.
Bash
Mot de passe fourni sur le site OverTheWire.
Level 1 → 2
Objectif : lire un fichier nommé -.
Bash
(Le ./ empêche le shell d'interpréter - comme une option de commande.)
Level 2 → 3
Objectif : lire un fichier dont le nom contient des espaces.
Bash
Level 3 → 4
Objectif : trouver un fichier caché dans un répertoire.
Bash
Level 4 → 5
Objectif : trouver le seul fichier lisible en texte humain parmi plusieurs.
Bash
Level 5 → 6
Objectif : trouver un fichier avec des critères précis (taille, droits, non exécutable).
Bash
Level 6 → 7
Objectif : trouver un fichier sur tout le système, appartenant à un user/group précis.
Bash
Level 7 → 8
Objectif : trouver un mot associé à un mot-clé dans un gros fichier texte.
Bash
Level 8 → 9
Objectif : trouver la ligne unique dans un fichier trié.
Bash
Level 9 → 10
Objectif : trouver une chaîne lisible précédée de texte spécifique dans un binaire.
Bash
Level 10 → 11
Objectif : décoder du base64.
Bash
Level 11 → 12
Objectif : déchiffrer un ROT13.
Bash
Level 12 → 13
Objectif : un fichier hexdump compressé plusieurs fois (gzip, bzip2, tar...).
Bash
Répéter file + décompression jusqu'à obtenir un fichier texte lisible.
Level 13 → 14
Objectif : utiliser une clé privée SSH fournie pour se connecter au niveau suivant.
Bash
Level 14 → 15
Objectif : envoyer le mot de passe courant à un port local pour recevoir le suivant.
Bash
Level 15 → 16
Objectif : même principe, mais en SSL/TLS.
Bash
Level 16 → 17
Objectif : un service SSL écoute sur une plage de ports (31000-32000) ; un seul renvoie une clé RSA privée pour bandit17.
Bash
Un des ports renvoie une clé privée RSA (-----BEGIN RSA PRIVATE KEY----- … -----END RSA PRIVATE KEY-----).
Important : copier cette clé et la sauvegarder sur sa propre machine locale (pas sur le serveur bandit) :
Bash
Level 17 → 18
Objectif : deux fichiers passwords.old et passwords.new ; une seule ligne diffère, c'est le nouveau mot de passe.
Bash
La ligne précédée de > dans la sortie du diff est le mot de passe de bandit18.
Notes générales
Toujours vérifier les permissions des fichiers de clé (chmod 600) avant de les utiliser avec ssh -i.
Les commandes de manipulation de fichiers locaux (création de clé, etc.) doivent être exécutées sur la machine locale, jamais depuis une session déjà connectée à un niveau bandit.
find, grep, strings, diff, sort | uniq reviennent souvent : ce sont des outils de base à maîtriser pour la suite du wargame.
Ressources
Site officiel : https://overthewire.org/wargames/bandit/
Discord / IRC OverTheWire pour l'entraide (indiqué sur le site officiel)# -CTF-writeup-
Mes writeup des challenges over theWire
