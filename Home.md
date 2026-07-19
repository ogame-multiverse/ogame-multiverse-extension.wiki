# OGame Multiverse
OGame Multiverse est une extension de navigateur conçue pour les joueurs gérant plusieurs comptes ou univers OGame simultanément. Elle centralise le suivi de vos sessions de jeu dans un panneau latéral du navigateur pour vous aider à mieux gérer votre temps d'inactivité sur chaque univers.

<img width="1400" height="488" alt="image" src="https://github.com/user-attachments/assets/6ab1311c-b57a-4746-8836-67e4fdd87a83" />

## Fonctionnalités
### Monitoring Multi-Univers
- L'extension détecte et liste automatiquement tous les univers OGame ouverts dans votre navigateur depuis son activation. Vous avez ainsi une vue d'ensemble immédiate de vos instances de jeu en cours.

## Suivi d'Inactivité
Pour chaque univers: 
- Visualisez le temps écoulé depuis la dernière interaction (actualisation ou navigation) sur l'onglet correspondant. Cette fonctionnalité vous permet d'identifier rapidement les onglets qui nécessitent votre attention.
- Définissez un seuil d'alerte (en minutes). L'extension vous notifie visuellement dès qu'aucune interaction n'a été détectée sur l'onglet depuis ce délai.
- Un bouton permet d'ouvrir directement l'onglet correspondant et de le rafraîchir simultanément.

> [!NOTE]
> L'ouverture de l'onglet et son rafraîchissement sont des actions manuelles, équivalentes à un rafraîchissement classique du navigateur. Il n'y a aucune automatisation dans ce processus.

## Monitoring des événements
Affichez le contenu de votre Event Box directement dans l'extension. Chaque indicateur est personnalisable et peut être désactivé selon vos préférences :
- Suivi distinct des flottes propres, amicales et hostiles.
- Affichage du nombre de messages non lus.
- Affichage du nombre de messages de chat non lus.

> [!WARNING]
> La précision de ce monitoring dépend de deux facteurs :
> - Gestion du navigateur : Lorsqu'un onglet est inactif, les navigateurs modernes peuvent suspendre ou "geler" les processus en arrière-plan pour économiser la mémoire, ce qui peut interrompre la mise à jour des données.
> - État de la session : Si votre session de jeu a expiré (déconnexion par le serveur OGame), l'extension ne sera plus en mesure de récupérer les dernières informations de votre Event Box.

> [!Note]
> Le monitoring des événements n'est affiché que lorsqu'un onglet d'univers OGame est actif.
>
> Si ce n'est pas le cas, alors seul le rappel d'inactivité est disponnible:
>
> <img width="353" height="285" alt="image" src="https://github.com/user-attachments/assets/5774c913-625b-4d57-a11a-b8426f2e6662" />

