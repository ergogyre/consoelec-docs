# Plugin ConsoElec

ConsoElec affiche votre consommation électrique dans un widget cadran : la puissance, les kWh et le coût, et l'écart avec votre consommation habituelle.

Deux sources sont disponibles :

| Source | Ce qu'il faut | Données |
|---|---|---|
| **Ecojoko** | un assistant Ecojoko et son compte | **en direct** : puissance toutes les 15 s, kWh et coût du jour, températures |
| **Enedis** | un compteur Linky et le plugin officiel **Enedis** de Jeedom, déjà configuré | **la veille** : kWh et coût, pic de puissance, courbe de charge sur 24 h, mois en cours |

> Plugin indépendant, non affilié à Ecojoko ni à Enedis. Ecojoko ne publie pas d'API : le plugin utilise celle de l'application web `service.ecojoko.com`. Il peut cesser de fonctionner si Ecojoko modifie son service. Le plugin sera alors corrigé dès que possible.

## Bientôt : d'autres sources

D'autres sources sont en préparation, pour afficher le direct d'un compteur déjà présent dans Jeedom : compteur Linky via un module TIC (plugin Téléinfo), ZLinky ou nrLINK en Zigbee, Shelly EM…

## Source Ecojoko

### Commandes créées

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

### Configuration

1. Activez le plugin.
2. Dans la configuration du plugin, saisissez l'**e-mail** et le **mot de passe** de votre compte Ecojoko. Ce sont les identifiants de l'application. Sauvegardez.
3. Cliquez sur **Tester la connexion et synchroniser** : un équipement est créé pour chaque passerelle Ecojoko.
4. Démarrez le démon (il se lance aussi automatiquement).

Options de la configuration du plugin :

- **Fréquence du direct** : intervalle de lecture de la puissance, 15 s par défaut et 10 s minimum.
- **Graduations du cadran** : valeurs en W séparées par des virgules. La dernière correspond au MAX. Adaptez-la à votre abonnement, par exemple `0,50,100,500,1000,3000,6000` pour 6 kVA. Le réglage existe aussi sur chaque équipement.

## Source Enedis

Enedis met à disposition les données du Linky avec **un jour de décalage**. Avec cette source, le cadran affiche donc la veille, en mode « Hier », et le dit clairement.

### Configuration

1. Installez et configurez le plugin officiel **Enedis** de Jeedom, si ce n'est pas déjà fait. C'est lui qui récupère les données chez Enedis.
2. Dans ConsoElec, cliquez sur **Ajouter mes compteurs Enedis** : un équipement « Linky » est créé pour chaque compteur du plugin Enedis.
3. Sur la page de l'équipement, saisissez votre **prix au kWh**, et l'abonnement par jour si vous voulez l'inclure, pour obtenir le coût.

Le plugin relit les données toutes les heures. Il n'a pas besoin du démon, qui ne sert qu'à Ecojoko.

### Commandes créées

| Commande | Unité |
|---|---|
| Consommation veille | kWh |
| Coût veille | € |
| Référence veille | kWh, moyenne des 7 jours précédents |
| Écart habituel | % |
| Puissance max veille | kVA |
| Consommation mois | kWh |
| Date des données | date du jour concerné |
| État | `ok`, ou un avertissement si Enedis n'a rien publié depuis plus de 2 jours |

Les valeurs sont historisées **à la date du jour qu'elles concernent** : vos graphiques restent justes.

## Le widget cadran

- **Arc du haut** : la puissance en direct.
- **Arc du bas** : l'écart avec votre consommation habituelle à cette heure-ci, de −20 % à +20 %. Il est en vert sous l'habitude, en rouge au-dessus.
**En direct (Ecojoko)**

- **Toucher le disque** fait défiler 4 vues :
  1. puissance, avec la courbe de la dernière heure ;
  2. kWh et coût du jour ;
  3. écart avec l'habitude ;
  4. températures.

Pour la courbe, laissez la commande Puissance historisée.

**Hier (Enedis)**

- **Arc du haut** : le pic de puissance de la veille.
- **Arc du bas** : l'écart entre la veille et la moyenne des 7 jours précédents.
- **Toucher le disque** fait défiler 4 vues :
  1. kWh et coût de la veille ;
  2. courbe de charge de la veille, de 0 h à 24 h, avec le pic ;
  3. écart avec l'habitude ;
  4. consommation du mois en cours.

Sur la page de l'équipement :

- **Affichage** : le cadran, ou le widget standard de Jeedom.
- **Température intérieure** : vous pouvez afficher une autre sonde Jeedom, par exemple si le capteur Ecojoko est au garage. Indiquez aussi le nom de la pièce.

## FAQ

**Le Linky affiche « Pas encore de données Enedis ».** Vérifiez que le plugin Enedis récupère bien la consommation journalière : sa commande « Consommation Jour » doit avoir une valeur.

**L'état affiche « Connexion Ecojoko refusée ».** Vérifiez vos identifiants en vous connectant sur service.ecojoko.com.

**La puissance ne bouge plus.** Le plugin relit la liste des passerelles toutes les 5 minutes pour relancer le direct. Si le blocage dure, redémarrez le démon et envoyez les logs `consoelec` et `consoelec_daemon`.
