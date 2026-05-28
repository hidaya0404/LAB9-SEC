# Rapport d'audit de sécurité - Application Android

## Informations générales

* **Application** : InsecureBankv2
* **Package** : `com.android.insecurebankv2`
* **Version** : 2.0
* **Date d'audit** : 28/05/2026
* **Auditeur** : [NOM]

---

## Résumé exécutif

L’audit de sécurité a été réalisé sur l’application Android `InsecureBankv2` à l’aide de l’outil Drozer. L’objectif était d’identifier les composants Android exposés, de vérifier les protections déclarées dans le manifeste et d’évaluer les risques associés.

L’analyse a révélé plusieurs faiblesses importantes. Plusieurs activités sensibles sont exportées sans permission, notamment `DoTransfer`, `ViewStatement` et `ChangePassword`. Un `Content Provider` nommé `TrackUserContentProvider` est également exporté sans permission de lecture ni d’écriture. Drozer a identifié des URI accessibles liées à ce provider. Un `Broadcast Receiver` nommé `MyBroadCastReceiver` est aussi exposé sans permission.

Les risques principaux concernent l’accès direct à des fonctionnalités sensibles, la fuite potentielle de données utilisateur, le déclenchement non autorisé de composants Android et l’augmentation de la surface d’attaque de l’application.

---

## Méthodologie

L’audit a été réalisé selon les étapes suivantes :

* Installation et lancement de l’application cible sur un émulateur Android.
* Installation et activation de l’agent Drozer sur l’émulateur.
* Connexion de la console Drozer depuis la machine hôte.
* Analyse statique du manifeste Android.
* Cartographie des composants exposés avec Drozer.
* Vérification des permissions associées aux composants.
* Identification des activités, services, receivers et providers exposés.
* Analyse des risques potentiels.
* Priorisation des vulnérabilités identifiées.
* Mapping des résultats avec OWASP MASVS/MASTG.

### Commandes Drozer utilisées

```bash
run app.package.list
run app.package.info -a com.android.insecurebankv2
run app.package.manifest com.android.insecurebankv2
run app.activity.info -a com.android.insecurebankv2
run app.service.info -a com.android.insecurebankv2
run app.broadcast.info -a com.android.insecurebankv2
run app.provider.info -a com.android.insecurebankv2
run scanner.provider.finduris -a com.android.insecurebankv2
```

---

## Découvertes principales

### 1. Activités sensibles exportées sans protection

Drozer a identifié plusieurs activités accessibles ou exportées sans permission spécifique.

Activités concernées :

* `com.android.insecurebankv2.LoginActivity`
* `com.android.insecurebankv2.PostLogin`
* `com.android.insecurebankv2.DoTransfer`
* `com.android.insecurebankv2.ViewStatement`
* `com.android.insecurebankv2.ChangePassword`

Les activités les plus sensibles sont :

* `DoTransfer`
* `ViewStatement`
* `ChangePassword`

Ces activités peuvent être liées à des opérations critiques comme le transfert, l’affichage de relevés ou le changement de mot de passe.

**Impact potentiel :**

Un acteur externe pourrait tenter d’appeler directement ces activités sans passer par le flux normal de navigation ou d’authentification de l’application.

---

### 2. Content Provider exposé sans permission

Un `Content Provider` exposé a été identifié :

```text
com.android.insecurebankv2.TrackUserContentProvider
```

Authority :

```text
com.android.insecurebankv2.TrackUserContentProvider
```

Permissions observées :

```text
Read Permission: null
Write Permission: null
```

URI identifiées par Drozer :

```text
content://com.android.insecurebankv2.TrackUserContentProvider/trackerusers/
content://com.android.insecurebankv2.TrackUserContentProvider/trackerusers
```

**Impact potentiel :**

Un provider exporté sans permission peut permettre la lecture ou la modification non autorisée de données si le code interne du provider l’autorise. Ce point est critique, car il peut conduire à une fuite de données utilisateur.

---

### 3. Broadcast Receiver exporté sans permission

Un `Broadcast Receiver` exposé a été identifié :

```text
com.android.insecurebankv2.MyBroadCastReceiver
```

Action associée :

```text
theBroadcast
```

Permission observée :

```text
Permission: null
```

**Impact potentiel :**

Une autre application installée sur le même appareil pourrait tenter d’envoyer un broadcast vers ce receiver. Si le receiver exécute une logique sensible, cela peut provoquer un déclenchement non autorisé.

---

### 4. Application débogable

Le manifeste indique que l’application est configurée avec :

```xml
android:debuggable="true"
```

**Impact potentiel :**

Cette configuration facilite l’analyse dynamique, le débogage et l’inspection de l’application. Elle ne doit pas être activée dans une version de production.

---

### 5. Sauvegarde Android activée

Le manifeste indique aussi :

```xml
android:allowBackup="true"
```

**Impact potentiel :**

Pour une application sensible, cette configuration peut présenter un risque d’extraction ou de sauvegarde de données applicatives.

---

### 6. Aucun service exporté détecté

Drozer indique :

```text
No exported services.
```

Aucun service exporté n’a été identifié. Ce point est positif, car il réduit la surface d’attaque liée aux services Android.

---

## Recommandations prioritaires

### 1. Corriger le Content Provider exposé

Le provider `TrackUserContentProvider` doit être corrigé en priorité.

Recommandations :

* Définir `android:exported="false"` si le provider est uniquement utilisé par l’application.
* Ajouter une permission de lecture avec `android:readPermission`.
* Ajouter une permission d’écriture avec `android:writePermission`.
* Valider toutes les entrées reçues par le provider.
* Limiter les URI accessibles.
* Vérifier qu’aucune donnée sensible n’est exposée.

---

### 2. Protéger les activités sensibles

Les activités sensibles suivantes doivent être rendues non exportées ou strictement protégées :

* `DoTransfer`
* `ViewStatement`
* `ChangePassword`
* `PostLogin`

Recommandations :

* Définir `android:exported="false"` pour les activités internes.
* Ajouter une permission personnalisée si une activité doit rester accessible depuis l’extérieur.
* Vérifier la session utilisateur avant d’afficher ou d’exécuter une fonctionnalité sensible.
* Empêcher l’accès direct aux écrans critiques.

---

### 3. Protéger le Broadcast Receiver

Le receiver `MyBroadCastReceiver` doit être limité ou protégé.

Recommandations :

* Définir `android:exported="false"` si le receiver est interne.
* Ajouter une permission personnalisée si le receiver doit rester accessible.
* Vérifier l’action reçue dans l’intent.
* Ne pas exécuter de logique sensible sans validation.

---

### 4. Désactiver le mode debug

La configuration suivante doit être supprimée ou désactivée en production :

```xml
android:debuggable="true"
```

Recommandation :

```xml
android:debuggable="false"
```

---

### 5. Désactiver la sauvegarde automatique

Pour une application manipulant des données sensibles, il est recommandé de désactiver :

```xml
android:allowBackup="true"
```

Recommandation :

```xml
android:allowBackup="false"
```

---

## Section Triage

| ID  | Composant                                             | Vulnérabilité                                                     | Confiance | Sévérité | Impact                                                                                    | Recommandation                                                                                                                  | Statut       |
| --- | ----------------------------------------------------- | ----------------------------------------------------------------- | --------- | -------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| V1  | `com.android.insecurebankv2.LoginActivity`            | Activité accessible sans permission spécifique                    | Élevée    | Moyenne  | Exposition du point d’entrée principal de l’application                                   | Vérifier que seule l’activité principale nécessaire reste accessible et contrôler strictement l’authentification                | À surveiller |
| V2  | `com.android.insecurebankv2.PostLogin`                | Activité exportée sans protection                                 | Élevée    | Moyenne  | Accès direct possible à un écran normalement accessible après authentification            | Définir `android:exported="false"` si l’activité est interne et vérifier la session utilisateur côté code                       | À corriger   |
| V3  | `com.android.insecurebankv2.DoTransfer`               | Activité sensible exportée sans permission                        | Élevée    | Élevée   | Accès direct potentiel à une fonctionnalité de transfert                                  | Définir `android:exported="false"` et ajouter un contrôle d’authentification/session avant toute opération                      | À corriger   |
| V4  | `com.android.insecurebankv2.ViewStatement`            | Activité sensible exportée sans permission                        | Élevée    | Élevée   | Accès direct potentiel aux relevés ou informations bancaires                              | Définir `android:exported="false"` et vérifier l’autorisation utilisateur avant l’affichage des données                         | À corriger   |
| V5  | `com.android.insecurebankv2.ChangePassword`           | Activité sensible exportée sans permission                        | Élevée    | Élevée   | Accès direct potentiel à la fonctionnalité de changement de mot de passe                  | Définir `android:exported="false"` et imposer une authentification forte avant modification du mot de passe                     | À corriger   |
| V6  | `com.android.insecurebankv2.TrackUserContentProvider` | Content Provider exporté sans permission de lecture ni d’écriture | Élevée    | Critique | Fuite, lecture ou modification potentielle de données utilisateur via des URI accessibles | Ajouter `android:readPermission` et `android:writePermission`, ou définir `android:exported="false"` si le provider est interne | À corriger   |
| V7  | `com.android.insecurebankv2.MyBroadCastReceiver`      | Broadcast Receiver exporté sans permission                        | Élevée    | Moyenne  | Déclenchement externe possible du receiver via l’action `theBroadcast`                    | Définir `android:exported="false"` ou protéger le receiver avec une permission personnalisée                                    | À corriger   |
| V8  | `AndroidManifest.xml`                                 | Application déclarée avec `android:debuggable="true"`             | Élevée    | Moyenne  | Facilite le débogage, l’analyse dynamique et les tests non autorisés en production        | Désactiver le mode debug dans les builds de production                                                                          | À corriger   |
| V9  | `AndroidManifest.xml`                                 | Sauvegarde activée avec `android:allowBackup="true"`              | Élevée    | Moyenne  | Risque d’extraction de données applicatives via mécanismes de sauvegarde                  | Définir `android:allowBackup="false"` pour une application sensible                                                             | À corriger   |
| V10 | Services Android                                      | Aucun service exporté détecté                                     | Élevée    | Faible   | Aucun risque direct identifié sur les services exportés                                   | Maintenir les services internes avec `android:exported="false"`                                                                 | Accepté      |

### Légende

* **Confiance** : degré de certitude de la découverte.
* **Sévérité** : gravité de la vulnérabilité.
* **Impact** : conséquence potentielle.
* **Statut** : état de traitement de la vulnérabilité.

Statuts utilisés :

* À corriger
* À surveiller
* Accepté
* Corrigé

---

## Mapping OWASP MASVS/MASTG

| ID | Vulnérabilité                                                     | Référence MASVS / MASTG                | Description                                                                                                                                                                                  |
| -- | ----------------------------------------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| V1 | Activités exportées sans protection                               | `MASVS-PLATFORM-1` / `MASTG-TEST-0029` | L’application doit utiliser les mécanismes IPC de manière sécurisée. Les activités sensibles ne doivent pas être accessibles directement depuis une autre application sans contrôle d’accès. |
| V2 | Content Provider exposé sans permission                           | `MASVS-PLATFORM-1` / `MASVS-STORAGE-2` | Un Content Provider exporté sans permission de lecture ou d’écriture peut exposer des données internes ou sensibles à d’autres applications.                                                 |
| V3 | URI du Content Provider accessibles                               | `MASVS-STORAGE-2`                      | Les données sensibles ne doivent pas être exposées via des URI accessibles sans contrôle d’autorisation.                                                                                     |
| V4 | Broadcast Receiver exporté sans protection                        | `MASVS-PLATFORM-1` / `MASTG-TEST-0029` | Les receivers exportés doivent être protégés par des permissions ou rendus non exportés afin d’éviter un déclenchement externe non autorisé.                                                 |
| V5 | Absence de permissions personnalisées pour les composants exposés | `MASVS-PLATFORM-1`                     | Les composants exposés doivent être protégés par des permissions adaptées lorsque leur accès externe est nécessaire.                                                                         |
| V6 | Activités sensibles accessibles sans contrôle renforcé            | `MASVS-AUTH-3` / `MASVS-PLATFORM-1`    | Les opérations sensibles doivent être protégées par une vérification d’authentification ou de session avant exécution.                                                                       |
| V7 | Application déclarée avec `android:debuggable="true"`             | `MASVS-RESILIENCE`                     | Le mode debug ne doit pas être activé dans une version de production, car il facilite l’analyse dynamique et le débogage non autorisé.                                                       |
| V8 | Sauvegarde activée avec `android:allowBackup="true"`              | `MASVS-STORAGE-2`                      | L’application doit éviter les fuites de données via les mécanismes de sauvegarde Android, surtout si elle manipule des données sensibles.                                                    |
| V9 | Aucun service exporté détecté                                     | Non applicable                         | Drozer indique `No exported services`. Aucun risque direct lié aux services exportés n’a été identifié.                                                                                      |

---

## Annexes

### Annexe A : Tableau de triage complet

Le tableau de triage complet est intégré dans la section **Triage** du présent rapport. Il classe les vulnérabilités selon la confiance, la sévérité, l’impact, la recommandation et le statut.

---

### Annexe B : Captures d'écran des preuves

Les captures d’écran associées à l’audit sont placées dans le document lab9.

Exemples de captures attendues :

* Capture de la console Drozer connectée à l’émulateur.
* Capture de la commande `run app.activity.info -a com.android.insecurebankv2`.
* Capture de la commande `run app.service.info -a com.android.insecurebankv2`.
* Capture de la commande `run app.broadcast.info -a com.android.insecurebankv2`.
* Capture de la commande `run app.provider.info -a com.android.insecurebankv2`.
* Capture de la commande `run scanner.provider.finduris -a com.android.insecurebankv2`.
* Capture du manifest affichant les composants exposés.
* Capture du manifest affichant les permissions déclarées.

---

### Annexe C : Mapping OWASP MASVS

Le mapping OWASP MASVS/MASTG est intégré dans la section **Mapping OWASP MASVS/MASTG** du présent rapport. Il permet de relier les vulnérabilités observées aux catégories de sécurité mobile correspondantes.

---

## Conclusion générale

L’audit Drozer de l’application `com.android.insecurebankv2` montre que plusieurs composants Android sont exposés sans protection suffisante.

Les risques les plus importants concernent :

* les activités sensibles exportées ;
* le Content Provider `TrackUserContentProvider` exposé sans permission ;
* le Broadcast Receiver `MyBroadCastReceiver` accessible sans permission ;
* la configuration `android:debuggable="true"` ;
* la configuration `android:allowBackup="true"`.

Le composant le plus critique est le Content Provider, car il est exporté sans permission de lecture ni d’écriture et des URI accessibles ont été identifiées par Drozer.

Les corrections prioritaires consistent à réduire l’exposition des composants, ajouter des permissions adaptées, vérifier l’authentification avant toute action sensible et renforcer la configuration du manifeste Android.

