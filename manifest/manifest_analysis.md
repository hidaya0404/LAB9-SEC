---

## `preuves/manifest/manifest_analysis.md`

```md
# Analyse du fichier AndroidManifest.xml

## Application analysée

- Package : `com.android.insecurebankv2`
- Nom de l’application : `InsecureBankv2`
- Version : `2.0`
- minSdkVersion : `15`
- targetSdkVersion : `26`
- Outil utilisé : Drozer
- Commande utilisée : `run app.package.manifest com.android.insecurebankv2`

## Informations générales

Le manifest montre que l’application utilise le package suivant :

```xml
package="com.android.insecurebankv2"

L’application est configurée avec :

android:debuggable="true"
android:allowBackup="true"
Permissions déclarées

Les permissions suivantes ont été observées :

android.permission.INTERNET
android.permission.WRITE_EXTERNAL_STORAGE
android.permission.SEND_SMS
android.permission.USE_CREDENTIALS
android.permission.GET_ACCOUNTS
android.permission.READ_PROFILE
android.permission.READ_CONTACTS
android.permission.READ_PHONE_STATE
android.permission.READ_EXTERNAL_STORAGE
android.permission.READ_CALL_LOG
android.permission.ACCESS_NETWORK_STATE
android.permission.ACCESS_COARSE_LOCATION
Permissions personnalisées

Drozer indique que l’application ne définit pas de permission personnalisée.

Résultat observé :

Defines Permissions:
- None

Cela signifie que les composants exposés ne sont pas protégés par une permission spécifique définie par l’application.

Activités observées

Les activités suivantes sont présentes dans l’application :

com.android.insecurebankv2.LoginActivity
com.android.insecurebankv2.FilePrefActivity
com.android.insecurebankv2.DoLogin
com.android.insecurebankv2.PostLogin
com.android.insecurebankv2.WrongLogin
com.android.insecurebankv2.DoTransfer
com.android.insecurebankv2.ViewStatement
com.android.insecurebankv2.ChangePassword
Activités exportées sensibles

Les activités suivantes sont exportées ou accessibles selon les résultats Drozer :

com.android.insecurebankv2.LoginActivity
com.android.insecurebankv2.PostLogin
com.android.insecurebankv2.DoTransfer
com.android.insecurebankv2.ViewStatement
com.android.insecurebankv2.ChangePassword

Les activités les plus sensibles sont :

com.android.insecurebankv2.DoTransfer
com.android.insecurebankv2.ViewStatement
com.android.insecurebankv2.ChangePassword

Ces activités peuvent être associées à des fonctionnalités critiques comme les transferts, les relevés ou le changement de mot de passe.

Provider exposé

Un Content Provider exporté a été identifié :

com.android.insecurebankv2.TrackUserContentProvider

Authority :

com.android.insecurebankv2.TrackUserContentProvider

Permissions observées :

Read Permission: null
Write Permission: null

Cela signifie que le provider n’a pas de permission de lecture ni de permission d’écriture.

Receiver exposé

Un Broadcast Receiver exporté a été identifié :

com.android.insecurebankv2.MyBroadCastReceiver

Action associée :

theBroadcast

Permission observée :

Permission: null

Le receiver est donc exposé sans permission.

Services

Drozer indique :

No exported services.

Aucun service exporté n’a été identifié.

Points de sécurité importants
1. Application débogable

Le manifest indique :

android:debuggable="true"

Cette configuration est dangereuse en production, car elle facilite l’analyse dynamique et le débogage de l’application.

2. Sauvegarde activée

Le manifest indique :

android:allowBackup="true"

Pour une application sensible, cette option peut représenter un risque si des données applicatives sont sauvegardées ou extraites.

3. Composants exportés sans permission

Plusieurs composants sont exposés sans permission :

activités sensibles ;
Broadcast Receiver ;
Content Provider.

Cela augmente la surface d’attaque de l’application.

4. Permissions sensibles

L’application demande plusieurs permissions sensibles :

SEND_SMS
READ_CONTACTS
READ_PHONE_STATE
READ_CALL_LOG
READ_EXTERNAL_STORAGE
WRITE_EXTERNAL_STORAGE
GET_ACCOUNTS
ACCESS_COARSE_LOCATION

Ces permissions doivent être justifiées et limitées au strict nécessaire.

Synthèse des composants exposés
Type	Composant	État d’exportation	Permission	Niveau de risque
Activity	LoginActivity	Accessible selon Drozer	null	Faible à moyen
Activity	PostLogin	Exportée	null	Moyen
Activity	DoTransfer	Exportée	null	Élevé
Activity	ViewStatement	Exportée	null	Élevé
Activity	ChangePassword	Exportée	null	Élevé
Service	Aucun service exporté	Non applicable	Non applicable	Faible
Receiver	MyBroadCastReceiver	Exporté	null	Moyen
Provider	TrackUserContentProvider	Exporté	null	Élevé
Recommandations globales
Désactiver android:debuggable en production.
Désactiver android:allowBackup pour les applications sensibles.
Mettre android:exported="false" pour les composants internes.
Ajouter des permissions personnalisées pour les composants qui doivent rester exportés.
Protéger le Content Provider avec android:readPermission et android:writePermission.
Vérifier l’authentification côté code avant toute action sensible.
Réduire les permissions Android demandées au strict nécessaire.
Refaire les tests Drozer après correction.
Conclusion

L’analyse du manifest montre que l’application com.android.insecurebankv2 expose plusieurs composants sans permission.

Les risques les plus importants concernent :

les activités sensibles ;
le receiver exporté ;
le Content Provider TrackUserContentProvider.

Le provider est le point le plus critique, car il est exporté sans permission de lecture ni d’écriture et des URIs accessibles ont été trouvées avec Drozer.