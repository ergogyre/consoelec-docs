# ConsoElec plugin

ConsoElec shows your electricity consumption in a dial widget: power, kWh and cost, and how far you are from your usual consumption.

Two sources are available:

| Source | What you need | Data |
|---|---|---|
| **Ecojoko** | an Ecojoko assistant and its account | **live**: power every 15 s, today's kWh and cost, temperatures |
| **Enedis** | a Linky meter and Jeedom's official **Enedis** plugin, already set up | **yesterday**: kWh and cost, peak power, 24 h load curve, current month |

> Independent plugin, not affiliated with Ecojoko or Enedis. Ecojoko does not publish an API: the plugin uses the one behind the `service.ecojoko.com` web app. It may stop working if Ecojoko changes its service; it will then be fixed as soon as possible.

> The plugin interface is available in English and French, following your Jeedom language.

## Coming soon: more sources

More sources are being prepared, to show live data from a meter already in Jeedom: Linky meter through a TIC module (Téléinfo plugin), ZLinky or nrLINK over Zigbee, Shelly EM…

## Ecojoko source

### Commands created

| Command | Unit | Update |
|---|---|---|
| Power | W | every 15 s (adjustable) |
| Apparent power | VA | every 15 s |
| Today's consumption | kWh | every 2 min |
| Today's cost | € | every 2 min |
| Today's reference | kWh | every 2 min: usual consumption at this time of day, according to Ecojoko |
| Deviation from usual | % | every 2 min |
| Indoor / outdoor temperature | °C | every 2 min, if you have the T/H sensor |
| Indoor humidity | % | every 2 min |
| Status | text | `ok` or the error message |

### Setup

1. Enable the plugin.
2. In the plugin configuration, enter the **e-mail** and **password** of your Ecojoko account. These are the login details of the Ecojoko app. Save.
3. Click **Test connection and sync**: one device is created for each Ecojoko gateway.
4. Start the daemon (it also starts automatically).

Plugin configuration options:

- **Live refresh rate**: how often power is read, 15 s by default and 10 s minimum.
- **Default dial scale**: values in W separated by commas. The last one is the MAX. Match it to your contract, for example `0,50,100,500,1000,3000,6000` for 6 kVA. It can also be set on each device.

## Enedis source

Enedis makes Linky data available **one day late**. With this source, the dial therefore shows yesterday, in “Yesterday” mode, and says so clearly.

### Setup

1. Install and set up Jeedom's official **Enedis** plugin, if not done already. It is the one that fetches the data from Enedis.
2. In ConsoElec, click **Add my Enedis meters**: a “Linky” device is created for each meter of the Enedis plugin.
3. On the device page, enter your **price per kWh**, and the daily standing charge if you want it included, to get the cost.

The plugin re-reads the data every hour. It does not need the daemon, which is only for Ecojoko.

### Commands created

| Command | Unit |
|---|---|
| Yesterday's consumption | kWh |
| Yesterday's cost | € |
| Yesterday's reference | kWh, average of the 7 previous days |
| Deviation from usual | % |
| Yesterday's peak power | kVA |
| Month consumption | kWh |
| Data date | date of the day concerned |
| Status | `ok`, or a warning if Enedis has published nothing for more than 2 days |

Values are historized **at the date of the day they relate to**: your charts stay accurate.

## The dial widget

- **Top arc**: live power.
- **Bottom arc**: deviation from your usual consumption at this time of day, from −20 % to +20 %. It is green below your usual level, red above.
**Live (Ecojoko)**

- **Tapping the disc** cycles through 4 views:
  1. power, with the curve for the last hour;
  2. today's kWh and cost;
  3. deviation from usual;
  4. temperatures.

For the curve, keep the Power command historized.

**Yesterday (Enedis)**

- **Top arc**: yesterday's peak power.
- **Bottom arc**: deviation between yesterday and the average of the 7 previous days.
- **Tapping the disc** cycles through 4 views:
  1. yesterday's kWh and cost;
  2. yesterday's load curve, from 0 h to 24 h, with the peak;
  3. deviation from usual;
  4. current month consumption.

On the device page:

- **Display**: the dial, or the standard Jeedom widget.
- **Indoor temperature**: you can show another Jeedom sensor instead, for example if the Ecojoko sensor is in the garage. Also enter the room name.

## FAQ

**The Linky device shows “No Enedis data yet”.** Check that the Enedis plugin fetches the daily consumption: its “Daily consumption” command must have a value.

**The status shows “Ecojoko login refused”.** Check your login details by signing in on service.ecojoko.com.

**Power stopped changing.** The plugin re-reads the gateway list every 5 minutes to restart the live feed. If it stays stuck, restart the daemon and send the `consoelec` and `consoelec_daemon` logs.
