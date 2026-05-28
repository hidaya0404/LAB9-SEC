# Checklist de fin d'audit

## Application auditée

* **Application** : InsecureBankv2
* **Package** : `com.android.insecurebankv2`
* **Outil principal utilisé** : Drozer
* **Date d'audit** : 28/05/2026
* **Auditeur** : Benchelha Hidaya

---

## Conformité de l'audit

* [x] Toutes les étapes du lab ont été suivies
* [x] L’émulateur Android était en cours d’exécution
* [x] L’agent Drozer a été installé sur l’émulateur
* [x] Le serveur embarqué de l’agent Drozer a été activé
* [x] Le port forwarding Drozer a été configuré avec `adb forward tcp:31415 tcp:31415`
* [x] La console Drozer a été connectée à l’émulateur
* [x] Les commandes Drozer ont été exécutées avec succès
* [x] Tous les composants Android principaux ont été analysés :

  * Activities
  * Services
  * Broadcast Receivers
  * Content Providers
  * Manifest
* [x] Le tableau de triage est complet
* [x] Les remédiations proposées sont spécifiques et applicables
* [x] Le mapping OWASP MASVS/MASTG est présent
* [x] Les preuves ont été organisées dans un dossier structuré

---

## Absence de données sensibles

* [x] Aucune donnée utilisateur réelle n’est présente dans le rapport
* [x] Aucun mot de passe n’est inclus dans le rapport
* [x] Aucune clé API ou clé secrète n’est incluse dans le rapport
* [x] Les captures d’écran ne contiennent pas volontairement d’informations sensibles
* [x] Les chemins système complets ont été évités ou limités
* [x] Les identifiants personnels ont été supprimés ou remplacés par des valeurs génériques
* [x] Les résultats Drozer documentés ne contiennent que des informations nécessaires à l’audit
* [x] Les données potentiellement sensibles n’ont pas été reproduites dans les fichiers de preuve

---

## Qualité du rapport

* [x] Le rapport final est bien structuré
* [x] Les vulnérabilités sont clairement expliquées
* [x] Les recommandations sont précises et actionnables
* [x] La documentation est complète
* [x] Le format des livrables est conforme aux attentes
* [x] Les fichiers de preuve sont organisés par type de composant
* [x] Les risques sont priorisés selon leur sévérité
* [x] Les résultats sont reliés aux composants concernés
* [x] Les vulnérabilités critiques sont mises en évidence
* [x] Les conclusions sont cohérentes avec les résultats Drozer

---

## Livrables vérifiés

* [x] `preuves/activities/exported_activities.txt`
* [x] `preuves/activities/activity_risks.md`
* [x] `preuves/services/exported_services.txt`
* [x] `preuves/services/service_risks.md`
* [x] `preuves/receivers/exported_receivers.txt`
* [x] `preuves/receivers/receiver_risks.md`
* [x] `preuves/providers/exported_providers.txt`
* [x] `preuves/providers/provider_risks.md`
* [x] `preuves/manifest/manifest_analysis.md`
* [x] `rapport_final.md`
* [x] `checklist_fin.md`

---

## Synthèse finale

L’audit de l’application `com.android.insecurebankv2` a permis d’identifier plusieurs composants exposés sans protection suffisante.

Les principaux risques concernent :

* les activités sensibles exportées ;
* le Content Provider `TrackUserContentProvider` exposé sans permission ;
* le Broadcast Receiver `MyBroadCastReceiver` exporté sans permission ;
* la configuration `android:debuggable="true"` ;
* la configuration `android:allowBackup="true"`.

Les recommandations proposées visent à réduire la surface d’attaque, protéger les composants exposés, renforcer les permissions et améliorer la configuration de sécurité du manifeste Android.

---

## Signature

Je soussigné(e), **Benchelha Hidaya**, certifie avoir réalisé cet audit dans un environnement de laboratoire autorisé, sans utilisation de données personnelles réelles et dans le respect des règles éthiques définies.

**Date** : 28/05/2026


