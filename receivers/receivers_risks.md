# Analyse des risques liés aux Broadcast Receivers exposés

## Application analysée

- Package : `com.android.insecurebankv2`
- Nom de l’application : `InsecureBankv2`
- Outil utilisé : Drozer
- Commande utilisée : `run app.broadcast.info -a com.android.insecurebankv2`

## Receiver identifié

| Receiver | État d’exportation | Permission | Action |
|---|---|---|---|
| `com.android.insecurebankv2.MyBroadCastReceiver` | Exporté | `null` | `theBroadcast` |

## Constat principal

Le receiver `MyBroadCastReceiver` est exporté et ne possède aucune permission de protection.

Drozer indique :

```txt
Permission: null

Le manifest montre également un intent-filter avec l’action :

theBroadcast
Risques identifiés
1. Envoi de broadcast par une application externe

Comme le receiver est exporté, une application externe installée sur le même appareil peut potentiellement envoyer un broadcast vers ce composant.

2. Absence de permission

Aucune permission n’est exigée pour appeler ce receiver.

Cela signifie qu’un broadcast correspondant à l’action theBroadcast peut être accepté sans contrôle de permission.

3. Déclenchement non autorisé

Si le receiver exécute une logique sensible dans le code source, cette logique peut être déclenchée par une application externe.

Le risque exact dépend du comportement réel du receiver dans le code.

Référence au manifest
<receiver
    android:name="com.android.insecurebankv2.MyBroadCastReceiver"
    android:exported="true">

    <intent-filter>
        <action android:name="theBroadcast" />
    </intent-filter>
</receiver>
Niveau de risque

Moyen.

Le niveau peut devenir élevé si le receiver exécute une action sensible, modifie des données, lance une activité sensible ou communique avec un serveur.

Recommandations
Mettre android:exported="false" si le receiver est utilisé uniquement par l’application.
Ajouter une permission personnalisée si le receiver doit rester accessible.
Vérifier strictement les intents reçus.
Ne pas exécuter directement une action sensible après réception d’un broadcast externe.
Ajouter des contrôles d’authentification ou de contexte avant toute action critique.
Conclusion

Le receiver MyBroadCastReceiver est exposé sans permission. Il représente un point d’entrée externe qui doit être limité ou protégé.