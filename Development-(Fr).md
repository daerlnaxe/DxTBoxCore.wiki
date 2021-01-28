# Just For Me / Juste pour moi
## Menu:  
 - [Commun](#Commun)
 - [ChooseBox](#Choosebox):

## Commun:
 - [ ] Rajouter une section pour les passwordbox
 - [ ] Dissocier le code par rapport aux fenêtres
 - [ ] Dans la mesure du possible un nouveau système d'algorithmes dénués d'interfaces va être créé pour manager les transferts, 
( probablement être écrit en .net Standart)

 - [ ] Modifier les box pour rendre plus modulaire, quand c'est possible.
 - [ ] Simplifier les box en utilisant soir le StringFormat, soit le multibinding converter
 - [ ] Nettoyer un peu le code des progress
 - [ ] Faire quelques screenshots
 - [ ] Mettre les fonctionnalités dans le wiki
 - [ ] Réfléchir à la dépendance d'un tracer afin d'unifier avec les applications ou faire à la place un système de messages à coupler


[retour menu](#Menu)

## ChooseBox:
### Notes: 
 - L'explorer de windows ne collapse pas les anciens dossiers quand on déploie une autre branche:
   * Le choix a été fait de collapser quand on utilise le mode recherche uniquement

### Todo:
 - [ ] Bug sur l'algorithme de recherche à cause de l'expand qui peuple les dossiers + la fermeture des dossiers enfants (décalage entre le signal de l'event et la population du sous dossier, sur les chemins longs)
 - [ ] Refresh complet (En test)
		- graphique
		- séparer view/view-model/model
		- Utiliser les ressources pour le texte
 - [ ] Réfléchir à merger le build pour lecteur et le build pour les autres drives
 - [ ] Nettoyer le code commenté si pas de bugs constatés
 - [ ] Voir pour vider les enfants quand collapsé
 - [ ] Trouver ou faire un icone pour le dossier "downloads"
 - [ ] Intégrer le système de gestion des erreurs sur la textbox de recherche (dont le refus de laisser un chemin finir par \
 - [ ] Intégrer la commande paste par le menu item, de sorte de lancer directement la recherche
 - [x] Mettre la possibilité de sensibilité à la casse dans la comparaison
 - [x] Locker la possibilité de sélectionner un dossier sur un select folder
 - [x] Locker la possibilité de sélectionner un fichier sur un select file
 - [x] Collapser les enfants
 - [x] Booléen pour utiliser les fonctions d'affichage des fichiers
 - [x] Expanse semble ne fonctionner qu'une fois'
 - [x] Afficher aussi les fichiers
 - [x] Peut être voir pour la recherche car ça ralentit pas mal, ou faire une icone.
 - [x] ~~Réfléchir si on doit laisser le signal remonter les parents~~ => Bug: engendre une panne cyclique

[retour menu](#Menu)