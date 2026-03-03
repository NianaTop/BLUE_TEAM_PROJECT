
SSH Brute Force Detection – Blue Team Lab

1. Objectif du projet

Ce projet a pour objectif de mettre en œuvre une approche défensive (Blue Team) en simulant une attaque par brute force SSH dans un environnement contrôlé, puis en développant un mécanisme automatisé de détection basé sur l’analyse des logs système Linux.

Compétences démontrées :

    Compréhension du fonctionnement de l’authentification SSH
    Analyse de journaux système Linux
    Utilisation d’expressions régulières (Regex)
    Développement d’un script Python de détection
    Identification de vulnérabilités liées à une mauvaise configuration

Projet réalisé uniquement dans un environnement virtuel pédagogique.

2. Environnement

Attaquant : Kali Linux
Cible : Ubuntu Server / Metasploitable
Réseau : VirtualBox Host-Only
Infrastructure isolée

Exemple d’adressage IP :

    Kali : 192.168.56.106
    Metasploitable : 192.168.56.108

Flux logique :

Kali → Tentatives SSH → Génération de logs → Analyse Python → Détection

3. Phase 1 – Simulation d’attaque

3.1 – Connexion SSH légitime

Pour vérifier le bon fonctionnement du service SSH, une connexion avec des identifiants valides a été réalisée depuis Kali :

bash
ssh vagrant@192.168.56.108

3.2 – Tentatives SSH échouées (Brute Force simulé)

Plusieurs tentatives de connexion SSH avec un identifiant invalide sont effectuées depuis Kali :

ssh fakeuser@192.168.56.108

Ces tentatives génèrent des entrées dans le fichier :

/var/log/auth.log

Exemple de ligne générée :

Failed password for invalid user fakeuser from 192.168.56.106 port 22 ssh2

4. Phase 2 – Analyse des logs

Le fichier /var/log/auth.log est analysé afin d’identifier :

    Les tentatives d’authentification échouées
    Les adresses IP sources
    Le nombre de tentatives par adresse

L’objectif est de détecter une activité anormale correspondant à un brute force.

5. Phase 3 – Script de détection

Un script Python a été développé pour automatiser l’analyse.

Fonctionnement :

    Lecture du fichier /var/log/auth.log
    Recherche des occurrences "Failed password"
    Extraction des adresses IP via expression régulière
    Comptage des tentatives par IP
    Déclenchement d’une alerte si un seuil (ex : 5 tentatives) est dépassé

import re

from collections import Counter

log_file = "/var/log/auth.log"

threshold = 5

pattern = re.compile(r"Failed password.*from (\d+\.\d+\.\d+\.\d+)")

ip_list = []

with open(log_file, "r") as file:

    for line in file:

        match = pattern.search(line)

        if match:

            ip_list.append(match.group(1))

counter = Counter(ip_list)

print("Rapport Détection Brute Force SSH \n")

for ip, count in counter.items():

    if count >= threshold:

        print("IP suspecte : {} | Tentatives : {}".format(ip, count))

6. Exemple de résultat

 Rapport Détection Brute Force SSH

IP suspecte : 192.168.56.106 | Tentatives : 7

7. Vulnérabilités identifiées

    Service SSH exposé sans limitation de tentatives
    Absence de protection contre les attaques par brute force
    Configuration par défaut insuffisamment sécurisée

8. Recommandations de sécurité

    Installation et configuration de Fail2ban
    Mise en place d’une authentification par clé publique
    Désactivation du login root via SSH
    Limitation des tentatives de connexion
    Configuration d’un firewall
    Supervision continue des logs

9. Compétences démontrées

    Analyse de logs Linux
    Compréhension d’une attaque brute force
    Développement d’un outil simple de détection
    Approche défensive structurée
    Identification et analyse de vulnérabilités

10. Conclusion

Ce projet illustre une démarche complète de détection d’intrusion basée sur l’analyse des journaux système.

Il met en évidence l’importance de la supervision, de la configuration sécurisée des services et de l’automatisation dans une approche défensive.

 



