## Indicateurs

* Nombre de mots par minutes
* Temps de réaction (latence entre les frappes)
* Taux d'erreur (distance de Levenshtein)
* Courbe de performance de la 1ère à la 30ème minutes de pratique

## Calculs

### Nombre de mots par minutes

* Un mot correspond à 5 caractères
* Nb mot = Nb total caractères / 5
* Nb mot / min = Nb mot / durée(en minutes)

### Temps de réaction

* Enregistrement de l'heure de la frappe (un timestamp)
* Temps de réaction entre 2 frappes : Temps 2 - Temps 1
* Cela permet ensuite de calculer le temps de réaction moyen par exemple

### Taux d'erreur

* Erreur : insertion, suppression, substitution
* Le taux d'erreur sera mesuré par la distance de Levenshtein
* [Distance de Levenshtein](https://dev.to/jmegnidro/distance-de-levenshtein-le-guide-ultime-pour-mesurer-la-similarite-textuelle-3m7f) : nombre minimal d'opérations nécessaire pour transformer une chaîne de caractères en une autre

### Courbe de performance

* Session divisée en intervalles de 5 minutes par exemple
* Pour chaque intervalles : Nb de mots par minutes, temps de réaction et taux d'erreurs
* Une courbe pour représenter l'évolution de chaque indicateur tout au long des 30 min
* Abscisses : temps en minutes; Ordonnées : indicateur