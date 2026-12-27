# Testing

How to check that [Thawmostat](README.md) works before you rely on it, what it can't do, and what to try if a sensor goes silent. For what can go wrong in use, see [RISKS.md](RISKS.md).

## Tests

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
