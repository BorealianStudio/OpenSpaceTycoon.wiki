Cette page à pour but de préciser les détails des contributions quand elle touchent au code source.

## préparation de l'environnement

Afin d'effectuer les développements pour un issue, il est recommandé de créer une branche dédié au ticket. Il est également préférable de la tenir à jour en faisant un "merge" depuis le master.

## Lancer les tests en local

Dans visual studio community 2015, aller dans l'onglet Test/Executer/

## Intégration continue

Il est possible d'intégrer travis à votre fork ce qui vous permet de profiter de l'intégration continue. L'intégration continue lance, à chaque push, une compilation du projet, une vérification du style du code et les tests automatiques. Les tests doivent être réussi pour qu'un dévelopement puisse être intégré au repo principale.

## Style du code

[règles de style du code](StyleCode)