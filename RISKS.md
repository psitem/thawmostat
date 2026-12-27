# Risks

This is a hobby project, not a certified safety device, and it comes with no warranty. It can fail in two ways: the water can freeze, or the heat can stay on. Decide which would be worse for you, and don't let this be the only thing protecting your animals. Check their water every day.

Below is a list of things that may go wrong with [Thawmostat](README.md), what happens when they do, and what can help.

## Set up alerts

The thermostat is designed to work without Home Assistant, but it can only warn you through it. If the board stops, Home Assistant may keep showing the last values, including **Outlets confirmed on**, as if all were well.

- In Zigbee2MQTT, turn on **availability** so that the board, sensors and outlets are shown as offline when they stop responding.
- In Home Assistant, set up alerts for the board going offline, **Sensor problem** and **Outlet problem**.
- These alerts depend on Home Assistant, Zigbee2MQTT and your network, so they won't reach you if one of those is down.

## The water could freeze

| What goes wrong | What happens | What helps |
| --------------- | ------------ | ---------- |
| The board loses power, crashes or loses its radio connection | Outlets that support the safety timer switch off when it runs out, within 60 minutes by default. They stay off until the board is back | Power the board reliably, and set up an alert for when it goes offline |
| The power goes out, the water freezes, and the air is above the heating threshold when the power returns | The heat may stay off while there is still ice in the dish | Check the water after every outage. See [Ice left after an outage](#ice-left-after-an-outage) |
| The sensors stop reporting | The last reading is used until **Sensor timeout**, 130 minutes by default. If that reading was warm, the heat stays off until then, however cold it gets | Use a shorter timeout if your sensors report often. Add a second sensor, and keep the batteries fresh, because cold weakens them |
| A sensor reads too warm, for example in the sun or near a heat source | The heat comes on late or not at all. The board can't detect this | Put the sensor in the shade, close to the dishes. With several sensors, the coldest one counts |
| The dish, its cord or its circuit fails | The outlet still reports that it is on. The board knows the outlet's state, not whether the water is warm | Check the water. If your outlet measures power, set up an alert for when it is on but using none |
| A device that relays Zigbee messages is switched off, such as a smart light at its wall switch | The board can lose contact with a sensor or an outlet | Keep relaying devices powered |
| A wireless update is running, or goes wrong | The thermostat is paused for up to 10 minutes. Faulty firmware could stop the board completely | Update in mild weather, and check that the board comes back |

### Ice left after an outage

The board measures the air, not the water, so it can't tell that a dish has frozen. After a power cut, it picks up where it left off:

- **If it was heating,** it heats again, but only until the air reaches **Heat off at or above**. That can be long before the ice has melted.
- **If it wasn't heating,** it stays off unless the air is at or below **Heat on at or below**, even if the water froze during the outage.

The same can happen whenever the dishes have been without heat for a while, for example after the board stopped or a circuit breaker tripped.

To thaw a dish, raise **Heat on at or below** above the current temperature. The board raises **Heat off at or above** along with it if needed. Once the ice is gone, set both back, "on" first and then "off".

## The heat could stay on

| What goes wrong | What happens | What helps |
| --------------- | ------------ | ---------- |
| The board stops while an outlet without timer support is on, or **Outlet safety timer** is 0 | The outlet stays on until the board is back or you switch it off | Use outlets that support the timer, and [test them](#not-all-outlets-support-a-shut-off-timer) |
| The power goes out while an outlet is on, and only the outlet comes back afterwards, not the board | The outlet can switch itself back on without its safety timer, and stay on | Set the outlet to stay off after an outage. See [An outlet can come back on without its timer](#an-outlet-can-come-back-on-without-its-timer) |
| All the sensors stop reporting while **Heat if sensors lost** is on | After **Sensor timeout**, the heat stays on in any weather until readings return | Set up an alert for **Sensor problem** |
| A sensor reads too cold | The heat stays on. The board can't detect this | Compare the reading with another thermometer now and then |
| The outlet's relay sticks | The outlet can't be switched off, whatever the board or its timer does | Use dishes with their own thermostat or thermal cutoff, on a GFCI circuit |

Find out what your dish does when it runs dry. If it can overheat, don't rely on this project to prevent that.

## What the safety timer does and does not do

The safety timer runs in the outlet, not on the board. It protects against **the board** losing power, crashing or losing its radio connection: once the board stops renewing the timer, the outlet switches itself off. That keeps the heat from staying on, but it can't keep the water liquid. See [The safety timer is a trade-off](README.md#the-safety-timer-is-a-trade-off).

It does **not** protect against:

- **Sensor failure.** While the board is running, it keeps renewing the timer, and **Heat if sensors lost** decides what happens when the sensors fail.
- **An outlet without timer support.** It stays on if the board dies, and the firmware can't prevent that. Use heated dishes that have their own thermostat or thermal cutoff.

When switching an outlet on, the board first sends only a timed On command. If the outlet doesn't confirm it, the board adds a plain On command 10 seconds later, for outlets that don't understand the timed one.

Once an outlet has confirmed switching on from the timed On alone, the board renews it with the timed On only. If two sends in a row go unconfirmed, the board adds the plain On again, because keeping the water liquid comes first. The board can't tell whether an outlet that reports nothing understands the timer, so those outlets, and groups, get both commands at every renewal. ThirdReality plugs are also sent their own countdown setting each time.

None of this guarantees that an outlet always has a timer running while it is on. The next two sections cover the main exceptions.

If you shorten the timer, the change takes full effect the next time the outlets switch on.

## Not all outlets support a shut-off timer

To start the safety timer, the board sends the standard Zigbee command to switch on for a limited time, but not every outlet supports it. One that doesn't can still switch on and off normally, so everything looks fine until the board dies. Then the outlet stays on, and nothing here can switch it off.

The board can't tell you whether the timer works, and neither **Outlets confirmed on** nor the outlet's specifications prove it. The only way to know is to test each model you use:

1. Set **Outlet safety timer** to 15 minutes, then let the heat switch on.
2. Unplug the board while the outlet is on, and leave it unplugged.
3. Check that the outlet switches itself off within 15 minutes.
4. Plug the board back in, and set the timer back to its old value.

The ThirdReality Smart Dual Plug (3RDP01072Z) has passed this kind of test. If your outlet doesn't switch off, use a different one, or only use it with dishes that are safe to leave on.

### An outlet can come back on without its timer

Some outlets return to their previous state after a power outage, but that doesn't mean their shut-off timer comes back too. The ThirdReality Smart Dual Plug, for example, can switch back on with no timer running.

This is normally brief. When the board starts, it tells every outlet to be on or off, usually within a minute, and switching one on starts its timer again. If only the outlet lost power, the board renews the timer within 5 minutes. But if the board doesn't come back, the outlet stays on until someone switches it off.

To avoid this, set the outlet to stay **off** when its power returns. In Zigbee2MQTT, this setting is usually called **power-on behavior**, if the outlet supports it. The board then switches the outlet on again if heat is needed. As with the timer, the price is that there is no heat until the board is back.
