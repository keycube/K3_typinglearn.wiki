### Scénario

**Utilisateur veut réaliser une session de 30 minutes**

Sur la page d'accueil il peut choisir : 1. de réaliser une session OU 2. de ne pas réaliser de session

Avec l'option 1 il est amené sur la page de début de session.

Avec l'option 2 il reste sur la page d'accueil.

**Début de session**

L'utilisateur a-t-il déjà réalisé une session dans le passé ?

1. Oui : Il lui est demandé de rentrer son nom d'utilisateur. Ensuite, sa session débute.

2. Non : Il est amené sur une page d'enregistrement où il choisit son nom d'utilisateur. Ensuite sa session débute.

Une session est associée à un nom d'utilisateur qui doit être unique. Mais un nom d'utilisateur peut être associé à plusieurs sessions.

**Fin de session**

1. L'utilisateur a fini la session alors ses résultats sont disponibles. Il est envoyé sur la page des résultats.

2. L'utilisateur quitte avant la fin de session. Ses résultats ne sont pas disponibles. S'il souhaite reprendre, son nom d'utilisateur lui est demandé et il est renvoyé au début de la session. 

### Schéma

[Flux d'utilisation ](https://www.figma.com/board/Lz8OUutKonsLvHsG80RGLO/Application-web?node-id=0-1&t=4QTcwFOq689YXCzT-1)
