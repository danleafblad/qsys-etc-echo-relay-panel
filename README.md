# ETC Echo Relay Panel – Q-SYS Plugin

A Q-SYS plugin that recalls presets on an ETC Echo Relay Panel (ERP) over HTTP. In Designer it is called **Echo Breaker Presets**. A single plugin instance can hold up to 16 named preset slots (for example "Breakers Off" and "Breakers On"), so you don't need one script per preset.

> **Warning: this plugin switches real electrical power.**
> - Do not use it for life safety or emergency lighting.
> - Do not use it to make a circuit safe to work on. The plugin's **Lockout** only blocks recalls sent from the plugin. It does not stop the panel, or anything else, from turning a circuit on. Follow proper electrical lockout/tagout procedures.
> - Check which circuits each preset controls before you connect it to a button, schedule or other automation.
> - The **Active** LEDs show what the panel reports, not a measurement of each breaker.

## Tested on

- **Panel:** ETC Echo Relay Panel (firmware version not recorded)
- **Q-SYS Designer:** 10.4.1

The plugin uses the same HTTP requests as the panel's own web page, so a panel firmware update could change or break them. If you use it with another firmware version, please open an issue with your results.

## Network security

The plugin sends commands over plain HTTP with no login. Keep the panel on a protected control network, away from guest or public networks.

## Install

1. Copy `ETC_Echo_Breaker_Presets.qplug` to `Documents\QSC\Q-Sys Designer\Plugins`.
2. Restart Q-SYS Designer.
3. Drag the plugin onto the schematic from **Schematic Library → Plugins → ETC → Echo Breaker Presets**.
4. Enter the panel's IP address in the **IP Address** field.

## Properties

| Property | Default | Notes |
|---|---|---|
| Number of Presets | 4 | Number of preset slots (1–16) |
| Default Space | 1 | Echo space assigned to new slots |
| HTTP Timeout (s) | 5 | |
| Status Poll Interval (s) | 30 | How often the panel's active preset is read. `0` reads it only at startup and after a recall |
| Debug Print | Errors | `None` / `Errors` / `All` |

## Controls

**Connection**
- **IP Address**: the panel's IP address
- **Status**: Online, Unreachable, Recall failed, and so on
- **Last Recalled**: the last recall the panel confirmed, with a timestamp
- **Last Response**: the result of the last recall, including the panel's HTTP reply if it sends one
- **Busy**: lit while a recall is waiting or being sent
- **Lockout**: a toggle that blocks every recall

**Quick Recall**
- **Preset Select**: a drop-down of the slot names
- **Recall Selected**: recalls the slot chosen in the drop-down
- **Recall By Slot**: an integer input that recalls that slot number, then resets to 0

**Per slot**
- **Name**, **Preset Number**, **Space**
- **Recall**: a trigger button
- **Active**: an LED that shows whether the panel reports this slot's preset as active in its space

Every control has a pin. On first load, slot 1 is "Breakers Off" (preset 1) and slot 2 is "Breakers On" (preset 2). Rename or renumber them as needed.

## Protocol

To recall a preset, the plugin sends this request:

```
POST http://<ip>/action.cgi
Content-Type: text/plain;charset=UTF-8

<setlevels><presetaction preset="N" space="S" action="activate" /></setlevels>
```

Requests, including status polls, go out one at a time with a short pause between them, so the panel never receives overlapping requests from the plugin.

The panel carries out a recall and then closes the connection without sending an HTTP reply. Q-SYS reports this as "Empty reply from server". The plugin treats it as a successful send and does not repeat the recall. It then reads the state back to confirm the recall (see below).

If the recall times out or can't connect, it is retried, up to 3 attempts in total. Turning on Lockout cancels queued recalls and retries.

To read the active presets, the plugin sends the same request as the panel's own Presets page:

```
POST http://<ip>/action.cgi

<setlevels><get_space_info /></setlevels>
```

The reply has one `<info space="1" name="Space 1" active_preset="2" ... />` entry per space. The panel has been seen to take over 4 seconds to answer, so this request always gets at least 15 seconds. A recall made during that time waits for it to finish.

About a second after a recall, the plugin reads the state back. If the panel still doesn't report the preset as active after 3 reads, Status shows a fault. The recall is not sent again.

The **Active** LEDs show only what the panel reports, so they follow changes made elsewhere at the next poll. If the state can't be read, they turn off. The report is the panel's own record of the active preset, not a measurement of each breaker.

A missed read is repeated after a second, and Status changes to Unreachable only after 3 misses in a row.

## License

MIT. See [LICENSE](LICENSE).

This is an independent project, not made, endorsed or supported by ETC or Q-SYS.
