# Projet Redis : jeu de quiz en ligne

## Présentation

Ce projet a été réalisé en trinôme avec Ali Bouyakhsass et Khalid El Hamraoui dans le cadre du cours sur les bases de données NoSQL. Il correspond au Projet A du cours : concevoir et construire avec Redis la base de données d'une plateforme de quiz en ligne où deux joueurs s'affrontent en duel.

Tout le travail a été fait avec des commandes Redis, sans programme Python. Les commandes ont été exécutées dans l'espace de travail de Redis Insight sur une instance Redis 7 lancée avec Docker.

## Contenu

1. `docs/Redis_Projet_A_Jeu_de_quiz.pdf` : énoncé du projet.
2. `docs/Compte_rendu_Redis_Projet_A.pdf` : compte rendu complet avec le plan des clés, les commandes et les captures.

## Ce que couvre le projet

1. Le choix des structures Redis pour chaque besoin : hachages pour les profils, ensembles pour les index, listes pour la file d'attente, ensembles triés pour le classement et chaînes avec expiration pour les sessions.
2. La création des joueurs, des sessions de 30 minutes et des index par ville.
3. La file d'attente et la formation des duels avec `RPUSH` et `LPOP`.
4. Les fiches de parties, le compteur de parties et les statistiques des joueurs.
5. Le classement général et les badges.
6. La persistance avec RDB et AOF, ainsi que le choix d'une politique d'éviction adaptée aux sessions.

## Remarque

Le dépôt ne contient pas de script d'installation, car l'énoncé impose de travailler uniquement avec des commandes Redis. Toutes les commandes sont dans le compte rendu et peuvent être rejouées dans Redis Insight.
