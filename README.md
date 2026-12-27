# Thawmostat: a standalone Zigbee thermostat for heated water dishes

TL;DR: An ESPHome-based Zigbee thermostat that automatically controls outlets based on ambient temperature without relying on Home Assistant being online, intended to control outdoor heated water dishes for my chickens.

<p align="center">
  <a href="images/bucket-waterer.webp"><img src="images/bucket-waterer.webp" width="48%" alt="Chickens gathered around the regular bucket waterer"></a>
  <a href="images/flock.webp"><img src="images/flock.webp" width="48%" alt="Chickens drinking from the heated water dish in the run"></a>
  <br>
  <em>Chickens suffering the indignity of illiquid water in their regular waterer vs happy chickens drinking liquid water from their heated dish.</em>
 </p>

## Background

I live in a place that experiences mild winters. Used to be that I worked from home and could just bring my chickens warm liquid water in the mornings and replenish it later in the day if needed, but that's no longer the case. Last winter I got them some cheap heated water dishes (Amazon [B0FKMJJ2VB](https://link.amazon/B05LcxhxC)) which lack any thermostatic control. They get the job done but often it's unnecessary to heat the water all day.

An automation in Home Assistant using a temperature sensor and smart outlet is the obvious solution but building automations that are robust against real-world conditions involves a ton of trial-and-error. Have you ever had a power outage and when Home Assistant comes back, the Zigbee2MQTT add-on didn't work without a subsequent restart? I have. 

With my Christmas staycation this year I decided to whip something up that works autonomously using _parts I already had on hand._ 

(An even more robust solution could be made with different choices, such as a hardwired sensor and relays, but this solution doesn't require soldering, breadboards, or messing with mains wiring)

## The Recipe

- ESP32-C6 development board with at least 4 MB flash.
- One to eight Zigbee temperature sensors supporting periodic temperature reports through direct binding.
- One or more Zigbee outlets supporting standard On/Off commands.

The firmware runs the ESP32-C6 as a Zigbee device/router that exposes standard Zigbee properties. Once joined to the Zigbee network and bound to the sensors and outlets, communication _should_ survive the Zigbee Coordinator going offline — assuming you have a _stable_ Zigbee mesh network. If you frequently have Zigbee devices becoming unavailable/non-responsive you should get that sorted before depending on three Zigbee devices being able to keep in communication with each other.

In theory, being a standard Zigbee device, it should work with any smart home platform that supports Zigbee and allows for creating Zigbee bindings and adjusting reporting settings. Home Assistant w/ Zigbee2MQTT is what I run and have tested, no special device handling was added to either.

<p align="center">
  <a href="images/zigbee-mesh.webp"><img src="images/zigbee-mesh.webp" width="580" alt="Zigbee2MQTT network map showing the controller, both dual outlets and the outdoor temperature sensor linked through a coop light"></a>
  <br>
  <em>What a decent Zigbee mesh should look like for this application. </em>
</p>

### Validated devices

| Device | Model |
|---|---|
| Controller | DORHEA 30-pin ESP32-C6 development board ([pinout](misc/README.md)) (Amazon [B0DKF4NQHC](https://link.amazon/B0iw7tHTj)) |
| Temperature sensor | Xiaomi LYWSD03MMC running [ZigbeeTLc](https://github.com/pvvx/ZigbeeTLc) firmware |
| Outlet | ThirdReality Smart Dual Plug ZP1 aka 3RDP01072Z (Amazon [B0FCFQHJ6H](https://link.amazon/B09ngYBMy)) |

<p align="center">
  <a href="images/board-and-case.webp"><img src="images/board-and-case.webp" width="32%" alt="ESP32-C6 board and case"></a>
  <a href="images/temperature-sensor.webp"><img src="images/temperature-sensor.webp" width="32%" alt="LYWSD03MMC temperature sensor mounted outside the coop, reading 34.9 °F"></a>
  <a href="images/dual-plug.webp"><img src="images/dual-plug.webp" width="32%" alt="ThirdReality Smart Dual Plug ZP1 with one receptacle in use"></a>
  <br>
  <em>My collection of parts.</em>
</p>

Literally any ESP32-**C6** board should do but note the GPIO expectations below. If you need to buy one, the Waveshare ESP32-C6-GEEK (Amazon [B0GTLN5WDC](https://link.amazon/B0htZnmck)) would be great for this application, tho it lacks an RGB LED and this firmware as-written wouldn't do anything with the LCD screen. Whatever you use, be sure it's an ESP32-**C6**; the C3, S2/S3, and original ESP32 do not support Zigbee.

Any Zigbee sensor and outlet(s) should work. I purchased my LYWSD03MMCs years ago and they've been rock solid for me as BLE devices but this is my first time converting one to Zigbee and it's my understanding that has become more complicated to do with newer hardware revisions. If I were buying new I'd look to SONOFF, the SNZB-02LD (Amazon [B0FCG8N5NC](https://link.amazon/B05I28jgC)) looks appealing to me for this purpose and I've had good experiences with other Zigbee sensors and outlets from them. 

### Optional 3D-printed case

[This case](https://github.com/psitem/dorhea-esp32-c6-enclosure) fits the 30-pin DORHEA board listed above, without GPIO headers. If you use a different board, check the PCB dimensions (roughly 52.4 × 28.2 mm) and the USB port and LED positions before printing.

<p align="center">
  <a href="https://github.com/psitem/dorhea-esp32-c6-enclosure/blob/main/ESP32-C6-Thermostat-V3-Preview.png"><img src="https://github.com/psitem/dorhea-esp32-c6-enclosure/blob/main/ESP32-C6-Thermostat-V3-Preview.png?raw=true" width="620" alt="V3 case with the lid fitted on the left and the open base showing the board clips, mounting tab and cable-tie shelf on the right"></a>
</p>

The [repo](https://github.com/psitem/dorhea-esp32-c6-enclosure) includes two base options — with and without a cable-tie shelf — and three lid options allowing for blocking off either USB-c port or leaving them both open. 

## Risks

This is a hobby project, not a certified safety device, and it comes with no warranty. It can fail in two ways: the water can freeze, or the heat can stay on. Decide which would be worse for you, and don't let this be the only thing protecting your animals. Check their water every day.

See [RISKS.md](RISKS.md) for what can go wrong, what happens when it does, and what helps, including the alerts to set up.

## Install

The first installation is over USB, using a data cable. After that, you can also [update over Wi-Fi](#update-over-wi-fi). The status LED is expected on GPIO8 and the BOOT button on GPIO9; check those pins in the YAML if your board is different.

### Flash the ready-made firmware with ESPHome Web

This is the easiest method, and you don't need to install ESPHome. It suits an ESP32-C6 board with at least 4 MB of flash, an RGB LED on GPIO8 and a BOOT button on GPIO9.

1. Download the `.bin` file from the [latest release](https://github.com/psitem/thawmostat/releases/latest), not the `.ota.bin` file.
2. Open [ESPHome Web](https://web.esphome.io/) in desktop Chrome or Edge. Select **Connect** and choose the board's serial port.
3. Select **Install**. Skip **Prepare for first use**.
4. Select **Choose File**, open the `.bin` file and select **Install**. Wait for it to finish before disconnecting the board.

If the board is already in use, update it as described below instead. ESPHome Web erases the board before installing this file, including its network, bindings, settings and Wi-Fi details.

### Build with ESPHome Device Builder

Use this method to change the pins or default settings, or if you prefer to build from source. It needs ESPHome 2026.12 or newer.

1. Create a device in ESPHome Device Builder. Open **Edit** and replace the entire configuration with the contents of [thawmostat.yaml](thawmostat.yaml).
2. Save and **Validate**. Select **Install**, choose the USB option for the computer the board is connected to, and select its serial port.

If Device Builder can't reach the board's USB port, choose the manual download option instead and save the **factory** format file. Then flash that file with ESPHome Web as described above, which erases the board first.

### Update a board that has already joined

You can update from Device Builder over USB, or [over Wi-Fi](#update-over-wi-fi). Both normally keep the network, bindings and settings. The exception is a USB install that opens in a new browser tab, which erases the board first. Afterwards, press **Interview** on the device in Zigbee2MQTT so that any new controls appear. The board sends all its values to the hub a few seconds after joining, so none should stay "Unknown".

Zigbee2MQTT remembers control names it has already read. If one keeps an old name (**Heating** instead of **Heat demand**), read the `description` attribute of `genBinaryInput` on endpoint 1 in the **Dev console**, then restart Zigbee2MQTT.

### Update over Wi-Fi

The board normally uses only Zigbee. The **Wireless update** switch restarts it on your Wi-Fi for up to 10 minutes, with Zigbee and the thermostat off.

**Set up Wi-Fi once.** Your Wi-Fi details are stored on the board, never in the YAML or the firmware files.

1. Connect the board to a computer with a USB data cable. The board offers Wi-Fi setup for 10 minutes after it starts.
2. Open [ESPHome Web](https://web.esphome.io/), select **Connect**, and choose **Configure Wi-Fi** from the menu. If the board isn't detected, try again after a few seconds; connecting restarts it.
3. Choose a 2.4 GHz network and enter the password.

About 15 seconds after it connects, the board turns Wi-Fi off again, and the page then says that Wi-Fi is off. That means setup is finished. Zigbee can be slow to connect while Wi-Fi setup is open. If you don't want Wi-Fi, power the board from a charger, and setup never opens.

**Update the board.**

1. Turn on **Wireless update**. The LED stays solid cyan.
2. After about 10 seconds, open `http://thawmostat.local` on a phone or computer on the same network. If that doesn't load, use the board's IP address, which your router can show you.
3. Choose the **OTA** firmware file and select **Install**. Use the `.ota.bin` file from the [latest release](https://github.com/psitem/thawmostat/releases/latest), or the OTA format download from Device Builder. The page refuses the factory file.

After the update, or after 10 minutes without one, the board restarts on Zigbee and the switch turns off.

- **From Device Builder:** turn on **Wireless update** first. Then enter the board's IP address under **Advanced options** > **Device IP or hostname** in the install window. Device Builder may say that the device hasn't been installed yet, because it rarely sees the board on the network.
- **If the Wi-Fi has changed:** when the board can't join within 2 minutes, it goes back to Zigbee. Connect it to a computer, and Wi-Fi setup is offered again.
- **While the update mode is on,** outlets that are on keep running on their own safety timer. The update page has no password, so anyone on your network can use it during that time.

## Set up (Zigbee2MQTT)

1. **Join:** turn on **permit join**, then power the board. The LED stops flashing blue when the board joins. If permit join was off when you powered the board, turn it on, then unplug the board and plug it back in.

2. **Sensors:** on each sensor's **Bind** tab, bind its temperature cluster to **endpoint 1** of the Thawmostat. Wake a battery-powered sensor, usually with a short button press, just before you click Bind. You can bind up to 8 sensors.

   Then, on the sensor's **Reporting** tab, configure `msTemperatureMeasurement` / `measuredValue`. For example:

   | Minimum interval | Maximum interval | Minimum change |
   | ---------------: | ---------------: | -------------: |
   | 10 seconds       | 30 seconds       | 10 (0.1 °C)    |

   You may need to wake the sensor again, for example by removing and refitting its battery. Make sure it reports even when the temperature is unchanged. The default warning and timeout settings also suit a sensor that reports once an hour.

3. **Outlets:** on the Thawmostat's **Bind** tab, choose **endpoint 1** as the source and bind **On/Off** to each outlet socket, or to a group. For a dual plug, bind each socket separately.

   You can have up to 16 outlet bindings. Any beyond that are ignored and raise **Outlet problem**. The board asks for room for 32 bindings in total, and the hub's own bindings use about 15 of them. Using more than a few outlet bindings has not been tested on hardware.

Zigbee2MQTT also binds the board's On/Off cluster to itself. Leave that binding in place; the board knows that the hub is not an outlet.

The board then asks each directly bound outlet to report its state back. This creates a binding that is stored on the outlet. Zigbee2MQTT's Bind tab only lists bindings that Zigbee2MQTT made itself, so this one does not appear there. To check that it worked, look for **Outlets confirmed on** while heating, or for "will report its state" in the board's log. Groups, and outlets that refuse the request, still work but are never shown as confirmed.

Zigbee2MQTT builds the device's controls automatically, so no converter is needed. Other Zigbee software that supports binding should work the same way, but this has not been tested.

## Settings

Changes are saved within about 10 seconds, so wait that long before cutting the power.

| Name                 | Endpoint | Default | Range        | Meaning |
| -------------------- | -------- | ------- | ------------ | ------- |
| Heat on at or below  | 1        | 1.5 °C  | 0 to 15      | Outlets switch on when the coldest sensor is at or below this |
| Heat off at or above | 2        | 3.5 °C  | 0 to 15      | Outlets switch off when the coldest sensor is at or above this |
| Thermostat enabled   | 1        | on      |              | Turn this off for the summer |
| Heat if sensors lost | 2        | on      |              | Whether to heat when no sensor is reporting |
| Sensor warning       | 6        | 70 min  | 5 to timeout | A sensor that is silent for this long, including after a restart, raises **Sensor problem** |
| Sensor timeout       | 3        | 130 min | 5 to 1440    | A sensor that is silent for this long is ignored |
| Outlet safety timer  | 4        | 60 min  | 0, 15 to 105 | The outlet turns itself off after this long if the board stops; 0 disables the timer |
| LED brightness       | 5        | 15%     | 0 to 100     | 0 turns the light off |
| Test outlets         | 3        | off     |              | Turns the outlets on for 2 minutes |
| Wireless update      | 4        | off     |              | Restarts the board on Wi-Fi for up to 10 minutes; see [Update over Wi-Fi](#update-over-wi-fi) |

Between the two thresholds, the heat stays as it was. To stop heating, lower "off" to the current temperature or below; lowering "on" alone does nothing.

Both heating thresholds cover 0 to 15 °C. If you choose values that can't work, the board adjusts them and reports the change: "off" is kept at least 0.5 °C above "on", and "on" stops at 14.5 °C. The board raises "off" when needed but never lowers "on", so the temperature that starts the heat doesn't change unless you change it. Out-of-range values for other settings are also adjusted.

These values are read-only:

| Name                 | Endpoint | Meaning |
| -------------------- | -------- | ------- |
| Temperature          | 1        | The coldest sensor's reading |
| Heat demand          | 1        | The board wants the outlets on |
| Sensor problem       | 2        | A sensor is overdue, faulty or missing, or none is reporting |
| Outlets confirmed on | 3        | Every bound outlet has reported that it is on |
| Outlet problem       | 4        | No outlet is bound, a command could not be sent or delivered, an outlet cannot be found, or an outlet has reported the wrong state for a minute |

## Behavior

- **Temperatures** outside -40 to 60 °C are ignored. The sensor's last good value is used until the sensor times out.
- **First start:** if no sensor reports at all, **Sensor problem** turns on after the **Sensor warning** time. The outlets stay off for one sensor timeout (130 minutes), then follow **Heat if sensors lost**. Bind your sensors and check that the temperature appears before relying on the board.
- **After a restart:** the last heat demand resumes. If the board was heating, it keeps heating at least until every previously known sensor has reported or the sensor timeout has passed. **Sensor problem** turns on if a known sensor hasn't reported within the **Sensor warning** time. If you removed that sensor on purpose, the problem clears after a day. A test in progress is canceled.
- **All sensors lost:** the board follows **Heat if sensors lost** until readings return. The thresholds then take over again. If the temperature is between them, the outlets stay as they are.
- **Retries:** an unconfirmed command is repeated after 10 seconds, again after another 30 seconds, and then every minute. Confirmed outlets are refreshed every 5 minutes. Reports from before the last on/off change do not count, and a failed delivery is retried without waiting for the refresh. A confirmation is trusted for 2 hours unless a newer report replaces it.
- **Manual switching:** if you switch a bound outlet by hand, the board switches it back.
- **Coordinator offline:** the board communicates directly with the sensors and outlets, so it should keep working. If it restarts while the coordinator is offline, it starts controlling the outlets after one minute. This has not been tested on hardware.

## What the safety timer does and does not do

The timer runs in the outlet. It protects against **this board** losing power, crashing or losing its radio connection. It does **not** protect against sensor failure: while the board is running, it keeps renewing the timer, and **Heat if sensors lost** decides what happens when the sensors fail.

When switching an outlet on, the board first sends only a timed On command. If the outlet doesn't confirm it, the board adds a plain On command 10 seconds later, for outlets that don't understand the timed one.

Once an outlet has confirmed switching on from the timed On alone, the board renews it with the timed On only. If two sends in a row go unconfirmed, the board adds the plain On again, because keeping the water liquid comes first. The board can't tell whether an outlet that reports nothing understands the timer, so those outlets, and groups, get both commands at every renewal. ThirdReality plugs are also sent their own countdown setting each time.

This does not guarantee that an outlet always has a timer running while it is on. An outlet without timer support stays on if the board dies, and the firmware cannot prevent that. Use heated dishes that have their own thermostat or thermal cutoff.

If you shorten the timer, the change takes full effect the next time the outlets switch on.

## LED

| LED                        | Meaning |
| -------------------------- | ------- |
| Flashing blue              | Not connected to the network |
| Solid blue                 | Waiting for the first temperature reading |
| Solid green                | Heating idle |
| Solid amber                | Heating |
| Brief cyan flash           | Temperature reading received |
| Alternating with white     | A sensor is overdue, faulty or missing |
| Alternating with purple    | An outlet problem, or no outlet is bound |
| Flashing red               | No usable temperature from any sensor |
| Solid white                | Outlet test |
| Flashing white             | BOOT has been held long enough to leave the network, or the board is leaving it |
| Alternating blue and white | Identify |
| Solid cyan                 | Wireless update mode |

For the two warnings, white or purple alternates with the solid blue, green or amber, so you can still see what the board is doing. If there is both an outlet problem and a sensor warning, the LED shows the outlet problem. While the LED flashes red, the board is following **Heat if sensors lost**.

**BOOT button:** tap it to test the outlets, or hold it to leave the network (see below).

**Identify**, which you start from your Zigbee software, and the flashing white warning are shown at full brightness, even if **LED brightness** is 0.

## Leave or change the network

1. If you are moving to another network, turn off **permit join** on the old one and turn it on for the new one.
2. With the board running, hold **BOOT** until the LED flashes white (5 seconds), then release it. If you hold it for more than 30 seconds, the flashing stops and releasing it does nothing.
3. Leave the board powered. It first switches the bound outlets off, which takes 6 to 30 seconds, while the LED keeps flashing white. It then forgets the network and restarts.
4. **Check that each outlet is off.** If the board can't reach an outlet, it notes that in the log and leaves the network anyway. It can no longer switch any outlet after that, so an outlet without a timer would stay on.
5. If needed, pair the sensors and outlets with the new network. Then follow the setup steps again. Bind both the sensors and the outlets again, even if you rejoin the same network.

## Fahrenheit in Home Assistant

The device reports all temperatures in Celsius. Home Assistant converts the temperature reading to your preferred unit, but it shows the two thresholds in °C because Zigbee2MQTT doesn't identify them as temperatures. To have the thresholds converted as well, add this under the device's entry in Zigbee2MQTT's `configuration.yaml`. This has not been tested.

```yaml
    homeassistant:
      analog_out_temperature_1:
        device_class: temperature
      analog_out_temperature_2:
        device_class: temperature
```

## Logs

Lines tagged `thawmostat` describe what the thermostat is doing. The Zigbee library's message-by-message detail is hidden. To see it, delete the `zigbee: INFO` line under `logger:` in the YAML.

## Testing

Watch the log over USB while testing, and start with a lamp as the load. To test sensor failures without a long wait, set **Sensor warning** to 5 and **Sensor timeout** to 10. Restore both settings afterwards.

| #  | Do this | Expected result |
| -- | ------- | --------------- |
| 1  | Tap BOOT | The outlets switch on, the LED is solid white, and the outlets switch off after 2 minutes |
| 2  | Raise "on" above the temperature, or chill the sensor to below "on" | The outlets switch on within seconds, and **Outlets confirmed on** follows |
| 3  | Set "on" back to 1.5 and "off" back to 3.5 | The outlets switch off once the reading is 3.5 or higher |
| 4  | Press the plug's button while heating | The plug switches back on within about 20 seconds, or about a minute if it doesn't report its state |
| 5  | Unplug an outlet, then change the heat demand | **Outlet problem** appears within about 2 minutes. The outlet switches to the right state soon after you plug it back in |
| 6  | Bind a second outlet, then unbind it | Each change is noticed within 30 seconds, and the unbound outlet is switched off |
| 7  | Remove one sensor's battery | **Sensor problem** appears at the warning time, and the other sensors stay in control |
| 8  | Remove the batteries from all the sensors | At the timeout, the outlets follow **Heat if sensors lost**. Try both settings |
| 9  | Refit the batteries | The problem clears and the thresholds take over again |
| 10 | Unplug the board while heating, then plug it back in | Heating resumes |
| 11 | Stop Zigbee2MQTT, then restart the board | The board controls the outlets again after about a minute |
| 12 | **Unplug the board while heating, and leave it unplugged** | The outlets switch off within the safety timer. Don't skip this test |
| 13 | Start an outlet test, then unplug the board | The outlets switch off within 2 minutes |
| 14 | Change the LED brightness, then use Identify | The brightness changes, and Identify alternates blue and white at full brightness |
| 15 | While heating, hold BOOT for 5 seconds and release it | The LED flashes white, the outlets switch off, and the board restarts and flashes blue. You then need to join and bind it again |
| 16 | Remove a sensor's battery, then restart the board | **Sensor problem** appears at the warning time |
| 17 | Turn on **Wireless update**, but don't install anything | The LED is solid cyan, and the board returns to Zigbee by itself after 10 minutes |
| 18 | Run it for a few days | The log shows no restarts, and no problems appear without a reason |

## Limitations

- "Delivered" does not mean "switched". Only an outlet's own report counts as confirmation.
- The board cannot detect a sensor that reports plausible but wrong values.
- The hub shows that there is a problem, but only the USB log shows which sensor or outlet has it.
- Identify works with the Identify command, not with "trigger effect".
- **The displayed temperature can be out of date.** When the board has no reading, Zigbee2MQTT and Home Assistant keep showing the last one. Check **Sensor problem** to see whether it is current. Other hubs may show -327.68 °C, which is Zigbee's "invalid" value.
- The board sends about three messages a minute to each socket that never confirms its state.
- If you remove or reset the board, the outlets keep the binding that reports their state to it. This does no harm, and Zigbee2MQTT does not list it. To clear it, remove the outlet from the network or factory-reset it.
- The board relays Zigbee messages for other devices, but not while the wireless update mode is on.
- Keep the plugs dry, and use outdoor-rated parts and a GFCI circuit.

## If a sensor goes silent

If the board stops receiving a sensor that still updates in Zigbee2MQTT, take the sensor's battery out for 10 seconds and refit it. Binding it again may not be enough.

This can happen when the board's network address changes, because the sensor may keep sending to the old address. You can see the current address on the board's **About** tab in Zigbee2MQTT. If refitting the battery doesn't help, pair the sensor again, then redo its binding and reporting settings.

## Library workaround

The firmware uses [luar123/zigbee_esphome](https://github.com/luar123/zigbee_esphome), pinned to commit `9ab081d`. When that revision receives a report with one value, it does not clear the `next` pointer left in a reused event (in `esp_zb_event.h`). It then follows that pointer, which can crash the board.

The YAML clears the pointer in the report callback, which runs before the library reads it. The callback locates the event from the value pointer that the library passes, and writes only if the pointer and type it finds there match.

- This is safe for the pinned revision because one- and two-byte values are stored inside the event itself.
- Because the commit is pinned, the layout cannot change unless you edit `ref`. If you do, check `esp_zb_event.h` again, and remove the workaround if the library has been fixed.
- The workaround does not cover the same flaw in **read** responses, so the firmware never reads attributes from other devices.
- If a report contains several values, the library uses only the first and never frees the others, which leaks a little memory. Temperature sensors and outlets normally send single-value reports, which don't cause this.

The proper fix is one line in the library's `init_report_attr_data`:

```cpp
this->event_.report_attr.variables.next = nullptr;
```

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).

The ready-made firmware files in the [latest release](https://github.com/psitem/thawmostat/releases/latest) are built from the `thawmostat.yaml` in the same release, with ESPHome 2026.12.2. They also contain GPLv3 code from [ESPHome](https://github.com/esphome/esphome) and from [zigbee_esphome](https://github.com/luar123/zigbee_esphome) at the commit pinned in the YAML. If you distribute compiled firmware yourself, the GPLv3 requires you to make the corresponding source code available as well.

The firmware also contains Espressif's esp-zigbee library, which is under the Apache License 2.0 but is partly supplied as precompiled files without source.

## Use of AI

This project was developed with AI assistance for firmware development, troubleshooting and documentation. Hardware testing was performed by the author.
