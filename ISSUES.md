# Known issues

Problems that affect [Thawmostat](README.md), and how the firmware deals with them.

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
