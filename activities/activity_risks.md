# Analyse des risques liés aux activités exposées

## Application analysée

- Package : `com.android.insecurebankv2`
- Nom de l’application : `InsecureBankv2`
- Outil utilisé : Drozer
- Commande utilisée : `run app.activity.info -a com.android.insecurebankv2`

## Activités identifiées

| Activité | État d’exportation | Permission | Niveau de risque |
|---|---|---|---|
| `com.android.insecurebankv2.LoginActivity` | Accessible selon Drozer | `null` | Faible à moyen |
| `com.android.insecurebankv2.PostLogin` | Exportée | `null` | Moyen |
| `com.android.insecurebankv2.DoTransfer` | Exportée | `null` | Élevé |
| `com.android.insecurebankv2.ViewStatement` | Exportée | `null` | Élevé |
| `com.android.insecurebankv2.ChangePassword` | Exportée | `null` | Élevé |

## Constat principal

Drozer montre que plusieurs activités sont accessibles et qu’aucune permission Android ne les protège.

Le champ observé pour ces activités est :

```txt
Permission: null

Cela signifie qu’aucune permission spécifique n’est exigée pour accéder à ces composants.

Risques identifiés
1. Contournement du flux normal de navigation

Une activité exportée peut être appelée directement sans passer par l’écran prévu par l’application.

Cela peut permettre de contourner certaines étapes de navigation ou de validation.

2. Accès direct à des fonctionnalités sensibles

Les activités suivantes sont particulièrement critiques :

DoTransfer
ViewStatement
ChangePassword

Dans une application bancaire, ces activités peuvent être liées à des opérations sensibles comme le transfert, l’affichage de relevés ou la modification du mot de passe.

3. Absence de permission de protection

Aucune permission n’est associée aux activités exposées.

Cela augmente le risque qu’une autre application tente d’interagir avec ces composants.

Référence au manifest

Les activités suivantes apparaissent comme exportées :

<activity
    android:name="com.android.insecurebankv2.PostLogin"
    android:exported="true" />

<activity
    android:name="com.android.insecurebankv2.DoTransfer"
    android:exported="true" />

<activity
    android:name="com.android.insecurebankv2.ViewStatement"
    android:exported="true" />

<activity
    android:name="com.android.insecurebankv2.ChangePassword"
    android:exported="true" />
Recommandations
Mettre android:exported="false" pour les activités internes.
Ajouter une permission personnalisée pour toute activité devant rester accessible depuis l’extérieur.
Vérifier côté code que l’utilisateur est authentifié avant d’accéder aux écrans sensibles.
Ajouter des contrôles de session avant les actions critiques.
Éviter d’exposer les activités liées aux transferts, relevés et mots de passe.
Conclusion

Les activités exposées représentent un risque important, surtout lorsqu’elles donnent accès à des fonctionnalités sensibles. Les activités critiques doivent être rendues non exportées ou protégées par des contrôles d’accès stricts.