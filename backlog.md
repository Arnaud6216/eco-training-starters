## USER STORIES

---

### Story 1 : Chargement initial plus rapide

**En tant que** nouvel utilisateur web,  
**je veux** que l'écran d'accueil charge en moins de 1,5 s  
**afin de** ne pas décrocher lors d'un pic de réseau lent.

- **Objectif :** temps de chargement < 1500 ms
- **BP associée :** réduire taille des ressources / lazy-loading
- **KPI :** LCP sur web (Lighthouse)
- **Tag roadmap :** M2

---

### Story 2 : Réduction poids images

**En tant que** utilisateur récurrent,  
**je veux** que les visuels du dashboard soient plus légers  
**afin de** Economiser de la data sur mon forfait.

- **Objectif :** 80% des images converties en WebP
- **BP associée :** compression d'images / formats modernes
- **KPI :** poids total dossier `/assets` < 2 Mo
- **Tag roadmap :** M3

---

### Story 3 : Accessibilité améliorée

**En tant que** utilisateur malvoyant,  
**je veux** que les contrastes texte/fond soient conformes AA  
**afin de** pouvoir utiliser l'app sans difficultés visuelle.

- **Objectif :** conformité AA WCAG
- **BP associée :** respect contrastes (RGESN 6.3)
- **KPI :** score accessibilité Lighthouse > 90
- **Tag roadmap :** M4

---

### Story 4 : Allègement du payload produit et mise en cache

**En tant que** utilisateur,
**je veux** recevoir uniquement les informations produit nécessaires à mon affichage et ne pas retélécharger les données inchangées,
**afin de** maximiser la rapidité de navigation et limiter la data consommée.

- **Objectif :** Nettoyage des réponses de l'API et activation du cache.
- **BP associée :** Allègement du payload + en-têtes HTTP Cache-Control (ou service worker).
- **KPI :** Poids moyen de la réponse de l'API produit < 5 Ko.
- **Tag roadmap :** M2.

---

### Story 5 : Optimisation des requêtes de filtres

**En tant que** utilisateur parcourant le catalogue,
**je veux** que mes choix de filtres s'appliquent de manière fluide sans bloquer l'interface,
**afin de** éviter d'envoyer des dizaines de requêtes inutiles au serveur à chaque clic.

- **Objectif :** Bloquer les requêtes intermédiaires pendant la saisie ou la sélection.
- **BP associée :** Implémentation d'un Debounce ou d'un bouton "Appliquer".
- **KPI :** Nombre de requêtes HTTP divisé par 3 lors d'une session de filtrage.
- **Tag roadmap :** M2.

---

### Story 6 : Remplacement du Polling par du Temps Réel

**En tant que** utilisateur,
**je veux** que le statut du stock et les promos soient à jour sans que mon navigateur ne rafraîchisse la page en boucle,
**afin de** économiser la batterie de mon appareil et de réduire la charge constante du serveur.

- **Objectif :**
  - Supprimer les requêtes HTTP planifiées toutes les X secondes.
  - Migration du Polling vers une architecture événementielle (WebSockets ou Server-Sent Events).
- **BP associée :**
- **KPI :** Réduction de 90% du volume total de requêtes de vérification d'état.
- **Tag roadmap :** M3.

### Story 7 : Nettoyage du code mort et dupliqué (La US qu'on a vue ensemble)

**En tant que** développeur,
**je veux** centraliser les fonctions redondantes et éliminer les éléments inutilisés,
**afin de** réduire la taille finale des fichiers et simplifier la maintenance.

- **Objectif :** Supprimer 100% du code mort identifié et fusionner les doublons.
- **BP associée :** Refactoring DRY et nettoyage du code mort.
- **KPI :** Taille des fichiers JS réduits de 20% .
- **Tag roadmap :** M4.
