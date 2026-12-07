# Wilson — Device Control

Wilson controls real devices, not only UI mockups. The device layer is shared by
the fast path, the agent tools and the UI.

---

## 1. Capability model

| Capability | Examples | UI |
|---|---|---|
| Light | On/off, brightness, colour, colour temperature | Tile + control card |
| Climate | Target temperature, current temperature | Thermostat card |
| Outlet | On/off, energy | Tile |
| TV | Power, volume, apps, navigation | Remote |
| Lock | State (integration planned) | Status only |
| Sensor | Temperature, contact, energy | Read-only |
| Speaker | Playback, volume, Bluetooth routing | Media card |

The same capability model drives the parser, the model’s tool schemas and the UI.
This avoids a different `when` branch for every new device type.

---

## 2. Protocols

### Tuya

- Local protocol, cloud OpenAPI and Thing SDK paths.
- Lights, sockets and some sensors.
- Real devices are used on the author’s home network.
- Status: beta; hardware-dependent.

### Tapo

- Local KLAP v1/v2, discovery, energy read.
- Status: beta; verification depends on the device.

### Android TV

- Remote Protocol v2 over the local network, mTLS.
- Pairing, buttons, apps, volume, Wake-on-LAN.
- Status: beta; one TV model tested.

### Bluetooth audio

- A2DP discovery, bond via the system dialog, routing and media controls.
- Status: beta.

---

## 3. Safety and honesty

- **Hidden devices.** A device can be hidden from the assistant; it disappears from
  the parser, the model context and the tools.
- **Risk tiers.** Locks, alarms and doors are high-impact; they require explicit
  confirmation. Some integrations are not shipped yet.
- **Honest state.** A command that fails becomes “not available” or “not sent”,
  not “done”.
- **Audit.** Device tool calls are recorded like any other tool call.
- **Undo.** The last action can be undone where the device model supports it.

---

## 4. Scenes and rooms

- One phrase activates a scene.
- User-created scenes are supported.
- Rooms group devices; “all off in the kitchen” is a room-level action.
- Scenes are part of the fast path, not only the LLM.

---

## 5. What is not implemented

- Home Assistant as a bridge.
- Matter/Thread commissioning.
- Zigbee/Z-Wave directly.
- A generic HTTP device (WLED, Tasmota, ESPHome, Shelly).
- Full lock/security integrations.

These are on the roadmap; the current prototype is honest about them.

---

## 6. Why the device layer matters

A home agent is only as good as its ability to act. Wilson’s device layer is not a
demo toggle: it has multiple protocols, a capability model, real hardware, hidden
devices and an honest failure path. That is the foundation for the CAS vision:
presence, routines, energy and security all depend on reliable device state.
