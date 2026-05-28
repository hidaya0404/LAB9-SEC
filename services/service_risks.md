# Analyse des risques liés aux services exposés

## Application analysée

- Package : `com.android.insecurebankv2`
- Nom de l’application : `InsecureBankv2`
- Outil utilisé : Drozer
- Commande utilisée : `run app.service.info -a com.android.insecurebankv2`

## Résultat observé

Drozer indique :

```txt
No exported services.

Constat principal

Aucun service exporté n’a été identifié dans l’application analysée.

Cela signifie qu’aucun composant de type service n’est directement accessible depuis une autre application selon les résultats Drozer.

Risques identifiés

Aucun risque direct lié aux services exportés n’a été identifié.

Niveau de risque

Faible.

Recommandations

Même si aucun service exporté n’a été détecté, il est recommandé de :

garder les services internes avec android:exported="false" ;
éviter d’exposer des services liés à des données sensibles ;
ajouter une permission personnalisée si un service doit être accessible par une autre application ;
vérifier que les services ne traitent pas d’informations sensibles sans authentification ;
refaire l’analyse après chaque modification du manifest.
Conclusion

Aucun service exporté n’a été détecté. La surface d’attaque liée aux services est donc limitée.