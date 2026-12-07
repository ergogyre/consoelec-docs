# ConsoElec plugin

ConsoElec shows your live electricity consumption in Jeedom, in a dial widget: power, today's kWh and cost, how far you are from your usual consumption at this time of day, and temperatures. This first version uses your **Ecojoko** assistant as its source.

> Independent plugin, not affiliated with Ecojoko. Ecojoko does not publish an API: the plugin uses the one behind the `service.ecojoko.com` web app. It may stop working if Ecojoko changes its service; it will then be fixed as soon as possible.

> The plugin interface is currently in French. Labels shown on screen are given below in quotes, with their translation.

## Coming soon: more sources

More sources are being prepared for a future version. The same dial will be able to show the consumption of a meter already in Jeedom, without Ecojoko: Linky meter through a TIC module (Téléinfo plugin), ZLinky or nrLINK over Zigbee, Shelly EM…

## Commands created

| Command (on screen) | Unit | Update |
|---|---|---|
| Power (« Puissance ») | W | every 15 s (adjustable) |
| Apparent power (« Puissance apparente ») | VA | every 15 s |
| Today's consumption (« Consommation jour ») | kWh | every 2 min |
| Today's cost (« Coût jour ») | € | every 2 min |
| Today's reference (« Référence jour ») | kWh | every 2 min: usual consumption at this time of day, according to Ecojoko |
| Deviation from usual (« Écart habituel ») | % | every 2 min |
| Indoor / outdoor temperature (« Température intérieure / extérieure ») | °C | every 2 min, if you have the T/H sensor |
| Indoor humidity (« Humidité intérieure ») | % | every 2 min |
| Status (« État ») | text | `ok` or the error message |

## Setup

1. Enable the plugin.
2. In the plugin configuration, enter the **e-mail** and **password** of your Ecojoko account. These are the login details of the Ecojoko app. Save.
3. Click **« Tester la connexion et synchroniser »** (test connection and sync): one device is created for each Ecojoko gateway.
4. Start the daemon (it also starts automatically).

Plugin configuration options:

- **« Fréquence du direct »** (live refresh rate): how often power is read, 15 s by default and 10 s minimum.
- **« Graduations du cadran »** (dial scale): values in W separated by commas. The last one is the MAX. Match it to your contract, for example `0,50,100,500,1000,3000,6000` for 6 kVA. It can also be set on each device.

## The dial widget

- **Top arc**: live power.
- **Bottom arc**: deviation from your usual consumption at this time of day, from −20 % to +20 %. It is green below your usual level, orange above.
- **Tapping the disc** cycles through 4 views:
  1. power, with the curve for the last hour;
  2. today's kWh and cost;
  3. deviation from usual;
  4. temperatures.

For the curve, keep the Power command historized.

On the device page:

- **« Affichage »** (display): the dial, or the standard Jeedom widget.
- **« Température intérieure »** (indoor temperature): you can show another Jeedom sensor instead, for example if the Ecojoko sensor is in the garage. Also enter the room name.

## FAQ

**The status shows « Connexion Ecojoko refusée » (Ecojoko login refused).** Check your login details by signing in on service.ecojoko.com.

**Power stopped changing.** The plugin re-reads the gateway list every 5 minutes to restart the live feed. If it stays stuck, restart the daemon and send the `consoelec` and `consoelec_daemon` logs.
