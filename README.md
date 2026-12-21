# RoomBook API

Projet fictif du TP « Automatisation du pipeline CI/CD » (module DevOps).
Gestion des réservations de salles : une salle ne peut pas être réservée deux fois
sur le même créneau, ni au-delà de sa capacité.

## Construire et tester

    mvn clean verify

## Lancer

    java -jar target/roombook-api-1.0.0-SNAPSHOT.jar

## Intégration continue

Le workflow `.github/workflows/ci.yml` construit et teste le projet à chaque push et pull request.
