# Q-SYS Plugin: ETC Echo Breaker Presets

A Q-SYS plugin that recalls presets on an ETC Echo relay/breaker panel over HTTP. A single plugin instance can hold up to 16 named preset slots (for example "Breakers Off" and "Breakers On"), so you don't need one script per preset.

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
| Status Poll Interval (s) | 30 | `0` turns polling off |
| Debug Print | Errors | `None` / `Errors` / `All` |

## Controls

**Connection**
- **IP Address**: the panel's IP address
- **Status**: Online, Unreachable, Recall failed, and so on
- **Last Recalled**: the last preset recalled successfully, with a timestamp
- **Last Response**: the result of the last recall, including the panel's HTTP reply if it sends one
- **Busy**: lit while a request is in flight
- **Lockout**: a toggle that blocks every recall

**Quick Recall**
- **Preset Select**: a drop-down of the slot names
- **Recall Selected**: recalls the slot chosen in the drop-down
- **Recall By Slot**: an integer input that recalls that slot number, then resets to 0

**Per slot**
- **Name**, **Preset Number**, **Space**
- **Recall**: a trigger button
- **Active**: an LED that shows the slot recalled most recently

Every control has a pin. On first load, slot 1 is "Breakers Off" (preset 1) and slot 2 is "Breakers On" (preset 2). Rename or renumber them as needed.

## Protocol

To recall a preset, the plugin sends this request:

```
POST http://<ip>/action.cgi
Content-Type: text/plain;charset=UTF-8

<setlevels><presetaction preset="N" space="S" action="activate" /></setlevels>
```

Requests, including status polls, go out one at a time with a short pause between them, so the panel never receives overlapping requests from the plugin.

The panel carries out a recall and then closes the connection without sending an HTTP reply. Q-SYS reports this as "Empty reply from server". The plugin treats it as a successful send and does not repeat the recall. It means the panel accepted the request, not that the breakers are confirmed to have moved.

If the recall times out or can't connect, it is retried, up to 3 attempts in total. Turning on Lockout cancels queued recalls and retries.

The status poll is a `GET /`. Any HTTP response, including 401 or 404, counts as Online. A missed poll is rechecked after a second, and Status changes to Unreachable only after 3 misses in a row.

**Active** and **Last Recalled** show the last recall this plugin sent successfully. They are not read back from the panel, so changes made elsewhere do not appear.
