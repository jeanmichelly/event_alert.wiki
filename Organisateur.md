### Créer un événement
![Créer un événement](http://image.noelshack.com/fichiers/2018/39/6/1538237511-create-event.png)

Le formulaire contient une liste dynamique pour les types d’alerte. L’organisateur peut alors ajouter autant de types d’alerte qu’il souhaite en cliquant sur le bouton « + ».

![Date formatée](http://image.noelshack.com/fichiers/2018/39/6/1538237573-dateformated.png)

La date de début et de fin sont formatées pour éviter des données erronées.

![Widget calendrier](http://image.noelshack.com/fichiers/2018/39/6/1538237609-calendar.png)

Le choix des dates se fait à l'aide d'un widget Jquery pour faciliter la saisie.

![Evénement validé](http://image.noelshack.com/fichiers/2018/39/6/1538237651-eventvalidated.png)

Lorsque le formulaire a été validé, un message d’information s’affiche pour indiquer à l’organisateur que l’admin doit le valider.

### Visualiser la liste des événements
![Liste des événements](http://image.noelshack.com/fichiers/2018/39/6/1538237747-list-events.png)

L’organisateur peut supprimer ou modifier ses événements directement dans la liste de ses événements. Il a également la possibilité de filtrer par titre, description, date de début/fin et lieu. Sur l’exemple ci-dessus j’ai cliqué sur le bouton « Filter » et des champs dynamiques ont été générés pour pouvoir filtrer par champs. D’autre part, le statut est en cours car l’admin doit valider l’événement avant de le mettre visible aux autres utilisateurs mais il peut avoir également ces statuts : 
![validate](http://image.noelshack.com/fichiers/2018/39/6/1538237786-validate.png), ![Bloquée](http://image.noelshack.com/fichiers/2018/39/6/1538237804-blocked.png).

### Modifier un événement
![Edit event](http://image.noelshack.com/fichiers/2018/39/6/1538237829-edit-event.png)

Lorsque l’organisateur clique sur le bouton jaune pour éditer, des champs éditables sont générés pour pouvoir modifier l’événement. Un bouton « sauvegarder » apparaît pour valider les modifications.

### Supprimer un événement
![Delete event](http://image.noelshack.com/fichiers/2018/39/6/1538237855-delete-event.png)

Lorsque l’organisateur clique sur le bouton rouge pour supprimer, un bouton « supprimer » apparaît pour valider la suppression.

### Visualiser la carte d'événements
![Map events](http://image.noelshack.com/fichiers/2018/39/6/1538237886-map-events.png)

Lorsque l’organisateur clique sur le bouton « Map » il peut visualiser ses événements sur une carte. Sur l’exemple ci-dessus j’ai cliqué sur l’événement et la fenêtre correspondante s’est affichée. Dans cette vue, il a la possibilité de supprimer mais pas de modifier contrairement à la vue « Liste »

### Visualiser la liste des alertes
![Liste alertes](http://image.noelshack.com/fichiers/2018/39/6/1538237940-list-alerts-organizer.png)

L’organisateur peut attribuer des droits de visibilité pour chaque alerte de ses événements. Pour chaque alerte, il faut récupérer la liste des éclaireurs. Il peut rechercher en auto-complétion les utilisateurs de l’application. Il a également la possibilité de filtrer par titre d’événement, type d’alerte, auteur, détails et lieu. Sur l’exemple ci-dessus j’ai cliqué sur le bouton « Filter » et des champs dynamiques ont été générés pour pouvoir filtrer par champs.

