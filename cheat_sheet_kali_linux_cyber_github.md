---
title: "Cheat Sheet - Commandes Kali Linux & Bases Cyber"
tags: [cyber, kali, linux, redteam, blueteam, cheatsheet]
source: "https://hackerdna.com/fr/blog/commandes-kali-linux"
updated: 2026-12-19
---

# Commandes Kali Linux : L'aide-mémoire essentiel

> **Rappel clé :** Il n'existe pas de « langage de commandes Kali ». Ce sont des commandes Linux standard (Debian/Ubuntu) accompagnées d'outils de sécurité. Une fois maîtrisées, elles fonctionnent aussi bien sur ta VM Kali que sur n'importe quel serveur cible lors d'un CTF ou d'un pentest.

## 1. Premiers réflexes & réglages par défaut de Kali

* **Utilisateur non-root :** Par défaut, tu es `kali` (mot de passe `kali`). Utilise `sudo` pour les actions privilégiées.
* **Shell par défaut :** Kali utilise `zsh` (et non `bash`). En cas de souci avec un script, ajoute `#!/bin/bash` en haut du fichier ou tape `chsh -s /bin/bash`.
* **Raccourcis indispensables :**
  * `Tab` : Autocomplétion des chemins et noms de fichiers (appuie deux fois pour voir toutes les options).
  * `Ctrl + R` : Recherche rapide dans l'historique des commandes déjà tapées.
  * `Ctrl + C` : Interrompre une commande en cours ou bloquée.

```bash
whoami                                  # Savoir quel utilisateur je suis
id                                      # Voir mon UID et mes groupes (docker, lxd, disk = critique)
uname -a                                # Version du noyau Linux et architecture
sudo apt update && sudo apt full-upgrade -y   # Mettre à jour Kali proprement (rolling release)
```

---

## 2. Navigation, lecture & fichiers spéciaux

```bash
pwd                                     # Afficher le répertoire courant
ls -la                                  # Tout lister (y compris fichiers cachés: .ssh, .env, .git, .bash_history)
cd ~                                    # Revenir au dossier personnel
cd -                                    # Revenir au répertoire précédent
cat fichier                             # Afficher un fichier court
less fichier                            # Lire un fichier long (/motif pour chercher, q pour quitter)
head -n 20 fichier                      # Afficher les 20 premières lignes
tail -n 20 fichier                      # Afficher les 20 dernières lignes
tail -f /var/log/auth.log               # Suivre un journal en direct (Blue Team / debug)
file truc                               # Identifier le vrai type d'un fichier (utile si extension trompeuse)
wc -l fichier                           # Compter le nombre de lignes (ex: vérifier une wordlist)
```

### Gérer les noms de fichiers pièges (acquis Bandit)
```bash
cat ./-                                 # Lire un fichier nommé "-"
cat ./"--spaces in this filename--"     # Fichier commençant par "--" et contenant des espaces
```

---

## 3. Recherche : `grep` et `find`

> Ajoute toujours `2>/dev/null` en fin de commande avec un compte peu privilégié pour masquer les erreurs « Permission denied » et garder des résultats lisibles.

```bash
# Chercher du texte dans des fichiers (récursif, insensible à la casse, numéros de ligne)
grep -rin "password" /var/www/ 2>/dev/null
grep -rin --include="*.php" "pass" /var/www/ 2>/dev/null
grep -ril "password" /var/www/ 2>/dev/null   # Lister uniquement les noms de fichiers

# Chercher des fichiers sur le système (toujours plus fiable que locate)
find / -perm -4000 -type f 2>/dev/null        # Binaires SUID (vecteur classique d'élévation de privilèges)
find / -name "*.conf" -mtime -7 2>/dev/null   # Fichiers .conf modifiés ces 7 derniers jours
find / -writable -type d 2>/dev/null          # Répertoires où je peux écrire
```

---

## 4. Permissions, utilisateurs & élévation de privilèges

* **Système de droits :** Lecture (`4`) + Écriture (`2`) + Exécution (`1`) = `7`.
* **À éviter absolument :** `chmod 777` (donne tous les droits à tout le monde, crée une faille de sécurité).

```bash
chmod +x script.sh                      # Rendre un script exécutable
chmod 600 id_rsa                        # Obligatoire pour qu'SSH accepte une clé privée
chown user:group fichier                # Changer le propriétaire (nécessite root)
sudo -l                                 # Lister ce que je peux exécuter avec sudo (1er réflexe PrivEsc)
cat /etc/passwd                         # Lister les utilisateurs locaux et leurs shells
```

---

## 5. Réseau & énumération (commandes modernes)

> Privilégie `ip` et `ss` plutôt que les anciennes commandes obsolètes (`ifconfig`, `netstat`).

```bash
ip a                                    # Afficher les interfaces et adresses IP
ip route                                # Afficher la table de routage et la passerelle par défaut
ss -tulpn                               # Lister les ports TCP/UDP en écoute et les processus (révèle localhost !)
curl -I https://example.com             # Récupérer uniquement les en-têtes HTTP (-v verbose, -L redirections, -k TLS auto-signé)
wget https://example.com/fichier        # Télécharger un fichier en conservant son nom d'origine
dig example.com MX                      # Interroger un enregistrement DNS précis (dig +short pour script)
host example.com                        # Résolution DNS rapide
nc -lvnp 4444                           # Ouvrir un écouteur (listener) pour recevoir un reverse shell
ssh user@ip -p 2220                     # Se connecter en SSH sur un port personnalisé
```

---

## 6. Processus & services

```bash
ps aux                                  # Lister tous les processus actifs et leurs propriétaires
ps aux | grep apache                    # Filtrer les processus par nom
top                                     # Moniteur de processus en direct (ou htop)
kill -9 PID                             # Forcer l'arrêt d'un processus via son identifiant
```

---

## 7. Notes de sécurité & bonnes pratiques Git

* **Ne jamais pousser sur Git** (même en dépôt privé) : clés SSH privées, mots de passe réels ou de labs sensibles, IP internes d'entreprise non anonymisées.
* **Lier dans Obsidian :**
  * `[[Réseau - Reconnaissance Nmap]]`
  * `[[Linux - Élévation de privilèges (GTFOBins)]]`
    
    
## Enchaîner les commandes (pipes, redirections & filtres)

```bash
# Pipe : envoyer la sortie d'une commande dans la suivante
cat access.log | grep 404 | wc -l

# Redirection : > écrase le fichier, >> ajoute à la fin (à privilégier)
echo "note" >> notes.txt

# Chaînage conditionnel
cmd1 && cmd2        # Lance cmd2 uniquement si cmd1 réussit
cmd1 || cmd2        # Lance cmd2 uniquement si cmd1 échoue
cmd1 ; cmd2         # Enchaîne sans tenir compte du succès

# Nettoyage et extraction
sort -u domains.txt                    # Trie et dédoublonne
cut -d: -f1 /etc/passwd                 # Extrait le 1er champ (séparateur ":")
tee users.txt                           # Écrit dans le fichier ET à l'écran

# Exemple réel : comptes avec shell de connexion -> liste propre + fichier
grep "sh$" /etc/passwd | cut -d: -f1 | sort -u | tee users.txt
```



