# Fonctionnalités du programme :
## 1. Fusion des fichiers CSV
**Description :**

Le programme doit fusionner plusieurs fichiers CSV présents dans un répertoire en un fichier consolidé unique. Cette fonctionnalité est essentielle pour centraliser les données avant toute opération de recherche ou de génération de rapport.

**SMART :**

* Spécifique : Fusionner tous les fichiers CSV valides dans un répertoire donné en un fichier unique avec des en-têtes alignés.
* Mesurable : Chaque fichier valide doit contribuer aux données du fichier consolidé. Le fichier fusionné doit inclure exactement toutes les lignes valides.
* Atteignable : La fusion gère les fichiers vides, en affichant un message d’avertissement si aucun fichier valide n’est trouvé.
* Réaliste : Seuls les fichiers CSV avec des colonnes standardisées (name, quantity, price, category) sont fusionnés.
* Temporellement définie : L’opération doit s’exécuter en moins de 2 secondes pour 10 fichiers contenant chacun 1 000 lignes.
## 2. Recherche dynamique dans l’inventaire
**Description :**

Permettre à l’utilisateur de rechercher des produits spécifiques dans le fichier consolidé en fonction de critères fournis (par exemple, catégorie ou nom du produit). Les résultats sont affichés sous forme de liste dans la console.

**SMART :**

* Spécifique : Afficher les produits correspondant aux critères donnés (par exemple, category="Electronics" ou name="Laptop").
* Mesurable : Tous les résultats correspondant aux critères doivent être retournés sans doublons.
* Atteignable : La recherche fonctionne uniquement avec les colonnes standardisées des fichiers CSV (name, quantity, price, category).
* Réaliste : Les critères sont simples et passés en ligne de commande ou en interaction texte.
* Temporellement définie : Les résultats doivent être affichés en moins de 1 seconde pour 10 000 lignes.
## 3. Génération de rapports récapitulatifs
**Description :**

Générer un rapport CSV contenant un résumé des stocks par catégorie, avec les colonnes categorie, quantite_totale et valeur_totale. Ce fichier exportable permet de visualiser rapidement l’état global des stocks.

**SMART :**

* Spécifique : Créer un fichier CSV contenant une ligne par catégorie, avec les totaux des quantités et des valeurs calculés.
* Mesurable : Toutes les catégories présentes dans les fichiers fusionnés doivent apparaître dans le rapport, même si la quantité ou la valeur est zéro.
* Atteignable : La génération échoue avec un message d’erreur si le fichier consolidé est vide ou corrompu.
* Réaliste : Les totaux sont calculés uniquement à partir des colonnes quantity et price.
* Temporellement définie : La génération d’un rapport pour 10 000 lignes doit prendre moins de 2 secondes.
## 4. Gestion interactive des paramètres
**Description :**

Avant d’exécuter les opérations principales, le programme doit permettre à l’utilisateur de confirmer ou modifier les paramètres du programme (répertoire source et fichier de sortie).

**SMART :**

* Spécifique : Afficher les paramètres par défaut et permettre leur modification par interaction texte dans la console.
* Mesurable : Les modifications des paramètres doivent être appliquées immédiatement et enregistrées pour la session actuelle.
* Atteignable : Les nouveaux paramètres sont saisis sous forme de texte clair (chemins relatifs ou absolus).
* Réaliste : Cette gestion n’a lieu qu’au démarrage, avant les opérations principales.
* Temporellement définie : La confirmation ou modification des paramètres doit être terminée en moins de 30 secondes.
## 5. Gestion des erreurs et des cas limites
**Description :**

Le programme doit détecter et gérer les erreurs courantes, comme les fichiers vides ou les données corrompues, tout en informant clairement l’utilisateur.

**SMART :**

Spécifique : Identifier les fichiers vides ou corrompus, signaler les erreurs, et continuer avec les fichiers valides.
Mesurable : Les erreurs détectées doivent être affichées avec des messages explicatifs dans 100 % des cas.
Atteignable : Les erreurs sont gérées via des validations simples et des exceptions Python.
Réaliste : Gérer les fichiers vides ou inexistants suffit dans le cadre du projet.
Temporellement définie : Les erreurs doivent être détectées et signalées immédiatement après leur apparition.