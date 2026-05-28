# Analyse des risques liés aux Content Providers exposés

## Application analysée

- Package : `com.android.insecurebankv2`
- Nom de l’application : `InsecureBankv2`
- Outil utilisé : Drozer

## Commandes utilisées

```txt
run app.provider.info -a com.android.insecurebankv2
run scanner.provider.finduris -a com.android.insecurebankv2

Provider identifié
Élément	                 Valeur
Nom du provider	         com.android.insecurebankv2.TrackUserContentProvider
Authority	             com.android.insecurebankv2.TrackUserContentProvider
État d’exportation       Exporté
Read Permission	         null
Write Permission	     null
Multiprocess Allowed	 False
Grant URI Permissions	 False


URIs accessibles identifiées

Drozer a identifié les URIs suivantes :

content://com.android.insecurebankv2.TrackUserContentProvider/trackerusers/
content://com.android.insecurebankv2.TrackUserContentProvider/trackerusers
Constat principal

Le provider TrackUserContentProvider est exporté sans permission de lecture ni permission d’écriture.

Drozer indique :

Read Permission: null
Write Permission: null

Cela représente un risque important, car un Content Provider exposé peut permettre à une autre application d’interagir avec des données internes.

Risques identifiés
1. Lecture non autorisée de données

Comme Read Permission vaut null, une autre application pourrait potentiellement lire des données exposées par ce provider.

2. Modification non autorisée de données

Comme Write Permission vaut null, le provider peut être exposé à des tentatives d’insertion, de mise à jour ou de suppression de données si le code interne l’autorise.

3. Énumération des URIs

Drozer a identifié des chemins accessibles, notamment :

/trackerusers

Cette information permet de comprendre une partie de la structure interne du provider.

4. Exposition possible de données utilisateur

Le nom TrackUserContentProvider et le chemin trackerusers suggèrent que le provider peut être lié au suivi ou aux informations des utilisateurs.

Le contenu exact doit être confirmé par une analyse contrôlée du code source.

Référence au manifest
<provider
    android:name="com.android.insecurebankv2.TrackUserContentProvider"
    android:exported="true"
    android:authorities="com.android.insecurebankv2.TrackUserContentProvider" />
Niveau de risque

Élevé.

Un Content Provider exporté sans permission représente un risque important, surtout dans une application bancaire ou une application manipulant des données utilisateur.

Recommandations
Mettre android:exported="false" si le provider n’a pas besoin d’être accessible par d’autres applications.
Ajouter une permission de lecture avec android:readPermission.
Ajouter une permission d’écriture avec android:writePermission.
Valider toutes les entrées reçues par le provider.
Restreindre les chemins accessibles.
Éviter d’exposer des données sensibles via un Content Provider.
Refaire un test Drozer après correction.
Conclusion

Le provider TrackUserContentProvider est le composant le plus critique identifié dans cette analyse. Il est exporté, sans permission de lecture ni d’écriture, et Drozer a trouvé des URIs accessibles.