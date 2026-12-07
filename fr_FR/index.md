# Plugin ConsoElec

ConsoElec affiche dans Jeedom votre consommation électrique en direct, dans un widget cadran : la puissance, les kWh et le coût du jour, l'écart avec votre consommation habituelle à cette heure-ci, et les températures. Cette première version utilise votre assistant **Ecojoko** comme source.

> Plugin indépendant, non affilié à Ecojoko. Ecojoko ne publie pas d'API : le plugin utilise celle de l'application web `service.ecojoko.com`. Il peut cesser de fonctionner si Ecojoko modifie son service. Le plugin sera alors corrigé dès que possible.

## Bientôt : d'autres sources

D'autres sources sont en préparation pour une prochaine version. Le même cadran pourra afficher la consommation d'un compteur déjà présent dans Jeedom, sans Ecojoko : compteur Linky via un module TIC (plugin Téléinfo), ZLinky ou nrLINK en Zigbee, Shelly EM…

## Commandes créées

| Commande | Unité | Mise à jour |
|---|---|---|
| Puissance | W | toutes les 15 s (réglable) |
| Puissance apparente | VA | toutes les 15 s |
| Consommation jour | kWh | toutes les 2 min |
| Coût jour | € | toutes les 2 min |
| Référence jour | kWh | toutes les 2 min : consommation habituelle à cette heure, d'après Ecojoko |
| Écart habituel | % | toutes les 2 min |
| Température intérieure / extérieure | °C | toutes les 2 min, si vous avez le capteur T/H |
| Humidité intérieure | % | toutes les 2 min |
| État | texte | `ok` ou le message d'erreur |

## Configuration

1. Activez le plugin.
2. Dans la configuration du plugin, saisissez l'**e-mail** et le **mot de passe** de votre compte Ecojoko. Ce sont les identifiants de l'application. Sauvegardez.
3. Cliquez sur **Tester la connexion et synchroniser** : un équipement est créé pour chaque passerelle Ecojoko.
4. Démarrez le démon (il se lance aussi automatiquement).

Options de la configuration du plugin :

- **Fréquence du direct** : intervalle de lecture de la puissance, 15 s par défaut et 10 s minimum.
- **Graduations du cadran** : valeurs en W séparées par des virgules. La dernière correspond au MAX. Adaptez-la à votre abonnement, par exemple `0,50,100,500,1000,3000,6000` pour 6 kVA. Le réglage existe aussi sur chaque équipement.

## Le widget cadran

- **Arc du haut** : la puissance en direct.
- **Arc du bas** : l'écart avec votre consommation habituelle à cette heure-ci, de −20 % à +20 %. Il est en vert sous l'habitude, en orange au-dessus.
- **Toucher le disque** fait défiler 4 vues :
  1. puissance, avec la courbe de la dernière heure ;
  2. kWh et coût du jour ;
  3. écart avec l'habitude ;
  4. températures.

Pour la courbe, laissez la commande Puissance historisée.

Sur la page de l'équipement :

- **Affichage** : le cadran, ou le widget standard de Jeedom.
- **Température intérieure** : vous pouvez afficher une autre sonde Jeedom, par exemple si le capteur Ecojoko est au garage. Indiquez aussi le nom de la pièce.

## FAQ

**L'état affiche « Connexion Ecojoko refusée ».** Vérifiez vos identifiants en vous connectant sur service.ecojoko.com.

**La puissance ne bouge plus.** Le plugin relit la liste des passerelles toutes les 5 minutes pour relancer le direct. Si le blocage dure, redémarrez le démon et envoyez les logs `consoelec` et `consoelec_daemon`.
