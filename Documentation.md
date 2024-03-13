# Documentation

## Fonctionnement

### Utilisateurs

- Le site est géré par un ou plusieurs administrateurs qui possèdent tous les droits (accès à la base de donnée, modifier les rôles...). Ils peuvent sélectionner certains utilisateurs et leur assigner le rôle de org-admin.
- Un org-admin peut gérer des organisations. Un org-admin peut inviter et supprimer des utilisateurs d'une organisation.
- Un utilisateur est le rôle de base de l'application. Il peut rejoindre des organisations publiques et créer et rejoindre des salons de jeu.

### Organisations

Il existe deux types d'organisations:
- Des organisations publiques qui seront visibles par tout utilisateur connecté. N'importe qui peut demander à rejoindre ces organisations. Lorsqu'une demande pour rejoindre une organisation a été effectuée, le(s) org-admin de l'organisation peut accepter ou non la demande.
- Des organisations privées qui ne sont pas visibles et seulement joignables via une invitation envoyée par le(s) org-admin de l'organisation. Les personnes sont invitées via un lien qui les font automatiquement rejoindre l'organisation sans validation supplémentaire. Le lien n'est utilisable qu'une seule fois et possède une durée déterminée par le(s) org-admin. (Une invitation est aussi possible pour les organisations publics)

Les org-admin des organisations peuvent aussi charger un document `.csv` contenant une liste d'emails. L'application enverra ensuite une invitation à rejoindre l'organisation à toutes les personnes dont leur mail est dans le fichier.

## Créer et rejoindre une partie

N'importe qui appartenant à une organisation peut créer une partie. L'utilisateur créant la partie sélectionne l'organisation avec laquelle il veut jouer et un salon est ensuite créé. Il suffit d'attendre que le salon soit plein (entre 3 et 5 joueurs) pour commencer à jouer.

L'utilisateur qui a créé la partie peut créer un lien d'invitation pour des personnes n'ayant pas encore de compte sur le site. Ce lien est valabne jusqu'à ce que la partie se lance. Si une personne cliquant sur le lien ne possède pas de compte, on lui propose de créer un compte pour pouvoir ensuite rejoindre le salon de jeu. Sinon, le lien mène directement au salon.

Pour rejoindre une partie public, il suffit de parcourir la liste des salons libres. Les salons affichés ont été créés à partir d'organisations publics, donc n'importe qui appartenant à ces organisations peuvent les rejoindre.

## Lien entre les pages du site

![Untitled Diagram(1)](https://github.com/CGI-Grenoble/1T-Bonnes-Pratiques-Green-IT/assets/58401906/560b7c27-01ce-471f-8727-3f3f4af1f40d)

## Modèle de données

![graphviz](https://github.com/CGI-Grenoble/1T-Bonnes-Pratiques-Green-IT/assets/58401906/8d80cf85-8f0a-4a56-be6b-79192d83efd7)


