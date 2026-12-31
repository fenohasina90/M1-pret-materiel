# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU003059 |
| **Nom et prénom** | MANGALAHY Fenohasina |
| **Date** | 28 Decembre 2026|
| **Durée réelle** | |
| **Dépôt public** | https://github.com/fenohasina90/M1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☒ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☒ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☒ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 15:50| 1 | remplissage des elements manquants dans la page `liste.html` | Aucun| |
| 16:00| 2 | remplissage des elements manquants dans le formulaire `formulaire.html` | Aucun| |
| 16:15| 3 | Ajout du style bootstrap de la page `liste.html` et de la page `formulaire.html` | La mise en place du bouton de repliement de navigation | mise en place du composant Collapse de Bootstrap |
| 16:50 | Capture d'ecran des pages `liste.html` et `formulaire.html` selon la largeur souhaitée | | | |
| 16:55| 5 | Construction de la page de détail `detail.html` | | |
| | 6 | | | |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : Le `meta viewport` permet de contrôler la taille et la mise à l'échelle du contenu sur les appareils mobiles. Séparer `thead` et `tbody` permet de structurer le tableau de manière plus claire.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : `id` est un identifiant unique pour un élément HTML, tandis que `name` est utilisé pour identifier les éléments de formulaire lors de l'envoi des données. PHP utilise principalement `name` pour récupérer les valeurs des champs de formulaire.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : La navigation se replie à une largeur inférieure à 768px. La classe qui commande ce seuil est `navbar-expand-md`.

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : partie3 / niveau 2
- **Essai seul avant le prompt** (durée, résultat) : 15 minutes, le bouton de repliement de la navigation ne s'affiche pas.
- **Prompt envoyé** : Avec Bootstrap 5, j'ai créé une barre de navigation avec un bouton de repliement. Cependant, le bouton ne s'affiche pas lorsque la fenêtre est réduite. Comment puis-je résoudre ce problème ?
- **Réponse retenue** (résumé) : Le repliement repose sur le composant Collapse de Bootstrap.
  ```html
    <button class="navbar-toggler" type="button"
        data-bs-toggle="collapse"
        data-bs-target="#menuPrincipal"
        aria-controls="menuPrincipal"
        aria-expanded="false"
        aria-label="Afficher le menu">
        <span class="navbar-toggler-icon"></span> 
    </button>

    <div class="collapse navbar-collapse" id="menuPrincipal">
    <!-- liens du menu -->
    </div>
  ```
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :
- **Apprentissage** (une phrase, avec vos mots) : 
  Il faut maitriser le fonctionnement du composant Collapse de Bootstrap pour que le bouton de repliement fonctionne correctement. 

### Échange n° 2

- **Partie / niveau** :
- **Essai seul avant le prompt** :
- **Prompt envoyé** :
- **Réponse retenue** :
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** :
- **Apprentissage** :

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| | | | |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :
- **Démarche suivie** :
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> 

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> 

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> 

**4. Différence entre `container` et `container-fluid`**

> 

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> 

**6. Intérêt et coût d'un framework CSS**

> 

---

## 7. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur
- [ ] Numéro ETU renseigné en tête de journal
- [ ] Journal placé dans `journal/seance-01/` du dépôt public
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
