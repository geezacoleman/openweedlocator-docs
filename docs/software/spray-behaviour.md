# How the OWL decides what its outputs do

The screens name things by what the OWL does, not by what is fitted: **Detection** is the camera side, an **output** is one of the switched 12 V channels (a nozzle on a sprayer), and **All outputs on** is what a sprayer calls blanket. Before 3.30.1 the same controls said spraying, nozzle and blanket spray.

From version 3.27 the OWL decides what its outputs do in one place, using fixed rules. This page sets those rules out. They are product decisions, not implementation details: change them only on purpose, and update this page when you do.

```{important}
**Fail-safe does not mean "fail off".** Turning the outputs off whenever something is uncertain sounds safe, but it is not always safe and it is often just annoying. A farmer who chose all outputs on for a fault gets an untreated strip instead. A rig that comes back from a reboot does nothing until someone notices. An OWL that stops when the phone goes to sleep cannot be left to work on its own. The rules below say exactly when the OWL stops, when it keeps going, and that it always says why.
```

## The rules

### 1. Faults follow `on_error`

`[System] on_error` in the configuration is the farmer's choice. It applies to every fault:

- the camera stops sending frames for more than 1 s
- dashboard and switch control, or the detection loop, stops responding
- a relay is stuck on
- AI detection stops or can't start (see below)

| `on_error` | Detection can still run (for example a stuck relay) | Detection cannot run (camera lost, AI stopped) |
|------------|------------------------------------------------------|------------------------------------|
| `off` (default) | All outputs off | All outputs off |
| `on` | Detection continues | All outputs on while detection is switched on |

The fault always shows on the status LED, the dashboards and the phone app, whichever value is chosen. A lost camera is restarted every second. With `on`, detection returns by itself when frames come back, and the OWL keeps trying for as long as it takes. With `off`, the camera comes back the same way but detection stays stopped (rule 5), and after 15 s without a camera the OWL restarts itself.

**AI never falls back to colour detection.** Colour detection only finds green, so in a crop it would act on the crop. When AI detection (`gog` or `gog-hybrid`) can't run, the OWL tries the following, in order:

1. **Retry the Hailo.** If the model runs on a Hailo accelerator, the OWL re-opens it 3 times, 2 s apart. The outputs carry on with no new detections meanwhile.
2. **Use the CPU version.** If the same model also has a CPU version (`.pt` or NCNN), it runs on the CPU. This is slower, so drive slower. The dashboards and the app show an amber "AI is running on the CPU" warning with **Try the Hailo again**. A Ute or Advanced status LED flashes code 10 and the buzzer beeps 3 times. This is a warning, not a fault: detection continues.
3. **Fault.** If there is no CPU version, or it won't load either, the OWL raises the `ai_lost` fault. At start-up, when no version of the model loads at all, it raises `ai_unavailable`. Both follow `on_error` like a lost camera, and both flash status LED code 10. The fault clears when AI runs again: try the Hailo again, choose another model, or switch detection mode. Detection doesn't come back by itself (rule 5).

A painted profile (`lut`) that won't load still falls back to colour detection, as before.

### 2. The hardware switch against the screen

- A Ute or Advanced switch set to **off** always wins. No dashboard, app or controller command can switch an output on, and that includes all outputs on.
- Switching it **on** starts detection. While it is on, the dashboard or app can choose detection, all outputs on or off.
- A Ute switch that is on at power-up starts detection.
- **Hold outputs on** and the **output test** still work with the switch off. Hold outputs on lasts for as long as it is held; an output test runs for the time it asks for (10 s at most).

### 3. A standalone OWL and its phone

The phone or tablet is a remote, not a lifeline. If it leaves, goes to sleep or switches to another app, nothing changes: the OWL carries on with what it was doing.

The one exception is hold outputs on. It is a lease held by the OWL. The screen renews it every second, and the OWL turns the outputs off by itself 1.5 s after the last renew. There is no time limit while it is held. A phone that walks out of range in the middle of a hold cannot leave the outputs on.

### 4. A networked OWL and its controller

- **The OWL follows the controller screen, always.** After a reconnect, a reboot or a cleared fault, it is put back to what the screen shows. If a command is lost on a weak link, it is sent again (at most every 4 s). After 3 sends with no answer, the OWL's card says "Not responding to commands".
- **Stop all is respected**, including by OWLs that were offline when it was pressed.
- **Losing the controller:** after 5 s with no word from the controller, the OWL raises a `link_lost` fault (status LED code 8).
  - Detection always continues.
  - All outputs on stops if `on_error = off` and keeps going if `on_error = on`.
- **When an OWL stops by itself**, the screen follows the OWL rather than restarting it. This covers setup, its own switch set to off, a fault, or a link-loss stop of all outputs on. Its button shows off, with the reason. If someone flips the OWL's own switch, the screen follows that too.

### 5. Detection never restarts by itself

The OWL forgets a request whenever something stops it:

- first-boot setup
- the switch going off
- a fault while `on_error = off`
- a link-loss stop of all outputs on (networked OWLs)

A person has to switch detection on again, on the screen or with the switch. The dashboards and the app say why it stopped, for example "Detection stopped: camera fault." In a cab with no screen, a Ute or Advanced status LED flashes code 9 while the switch is still on after such a stop: switch it off and on again. A fault's own code flashes first. A request made during first-boot setup is refused, not saved for later.

### 6. No maximum on-time

An output that is on stays on for as long as the reason for it lasts: a run of dense weeds holds an output on, all outputs on runs until someone stops it, and hold outputs on lasts as long as it is held. Nothing switches an output off just because it has been on for a while: in the field a limit like that showed up as nozzles cutting out at set intervals. Only an output test, which asks for a set time, has a limit (10 s).

### 7. Shutdown and crashes

- On a normal stop the outputs go off first, before anything slow.
- After any exit (including a crash or `kill -9`), `owl.service` drives the relay pins it used low (`ExecStopPost`, `tools/relays_off.py`). Units installed before 3.27 get this the next time `owl_setup.sh` runs.

## Priority, highest first

When several things apply at once, the first one in this list decides:

1. First-boot setup: off
2. The hardware switch set to off: off
3. Any fault, with `on_error = off`: off
4. Lost controller during all outputs on, with `on_error = off`: off
5. A fault that stops detection, with `on_error = on`, while detection is asked for: all outputs on
6. Otherwise: what the operator asked for (off, detection or all outputs on)

Hold outputs on and the output test are not in this list. They run on top of it (hold outputs on while held, an output test for its set time), and they stop for first-boot and for faults while `on_error = off`.

## For developers

- The list above is `utils/spray_mode.py` `resolve()`. It is the only place these rules live. `owl.py` `_apply_spray()` applies the result, and `RelayController.set_mode()` is the only code that switches outputs. Never call the relays' `all_on()` or `all_off()` from anywhere else.
- Every request (dashboard, app, controller, agent, switch) goes through `Owl.request_spray()`. Hold outputs on goes through `Owl.hold_spray()`.
- `tests/unit/test_spray_mode.py` checks every combination of inputs against these rules, and `tests/owl/test_spray_owner.py` checks them on a real OWL. If one of those tests fails, the code has drifted from this page. Fix the code, unless the rule itself was changed on purpose, in which case update this page too.
- The MQTT `spray` and `faults` state fields are described in [Wireless control](../controllers/wireless/index.md).
