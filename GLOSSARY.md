# WDBattery Plugin

The vocabulary for turning the Wireless-Device-Battery-Monitor project into a TrafficMonitor plugin: what a **slot** is, how a device is bound to one, and what the plugin shows for each of them.

The canonical terms below are the English ones used in code, issues and specs; the Chinese rendering after each term is the same concept, not a synonym to choose between.

## Language

### Slots

**Slot** (槽位):
One of the eight fixed display positions the plugin exposes to TrafficMonitor. A slot holds one device's battery reading, or holds nothing.
_Avoid_: item, entry, field, placeholder

**Slot id** (槽位 id):
The stable identifier of a slot (`wdbm_slot_1` … `wdbm_slot_8`). It never changes, and it is not derived from any device name.
_Avoid_: device key, item id, index

**Slot binding** (槽位绑定):
The assignment of a device to a slot. A binding is made by the user and survives restarts; it is what gives a slot its device.
_Avoid_: pairing, mapping, assignment

**Unbound slot** (未绑定槽位):
A slot with no slot binding. It shows an em dash rather than a reading.
_Avoid_: empty slot, free slot

**Category** (类别):
The kind of device a slot is bound to (mouse, headset, keyboard, controller, phone, microphone, speaker, other). Category is an attribute of the binding, not of the device.
_Avoid_: type, kind, class

### Readings

**Device** (设备):
A wireless peripheral whose battery level the project can report on, identified by a stable device key that survives being moved between USB ports.
_Avoid_: peripheral, gadget, endpoint

**Reading** (读数):
The battery information for one device at one moment: percentage, charging state, and the device's display name.
_Avoid_: sample, measurement, value

**Value text** (值文本):
The short text a slot shows in the host: a percentage, a percentage with a charging marker, an em dash for an unbound slot, or a question mark when the device is known but its battery is not.
_Avoid_: label, caption, display string

**Source** (来源):
Where a reading came from — a 2.4 GHz receiver, Bluetooth GATT, a Fast Pair broadcast, or the Windows device property. Source tells the user how much to trust the reading.
_Avoid_: channel, backend, transport

**Alias** (别名):
A user-chosen name for a device, shown instead of the device's own name.
_Avoid_: custom name, nickname, rename

**Ignore list** (忽略列表):
The set of devices the user does not want to see at all. Ignored devices occupy no slot and appear in no tooltip.
_Avoid_: blacklist, exclusion list, hidden devices

### Freshness

**Snapshot** (快照):
The complete set of readings taken at one moment, each carrying the time it was taken. The plugin's background work produces snapshots; the host only ever reads the latest one.
_Avoid_: poll result, frame, cache

**Freshness** (新鲜度):
How much the user should trust a reading, judged from how long ago it was taken.
_Avoid_: staleness, age, validity

**Fresh**:
A reading taken recently enough to act on.
_Avoid_: valid, good, live

**Delayed**:
A reading that is older than the fresh window but still usable.
_Avoid_: stale, old, cached

**Stale**:
A reading too old to trust; the user is told rather than shown a confident number.
_Avoid_: expired, invalid, outdated

**Poll context** (轮询上下文):
The per-round working set handed to the device drivers during one sweep — the enumerated connections, the devices already handled this round, and the readings produced so far.
_Avoid_: scan state, driver context, enumeration

### Presenting

**Tooltip**:
The single detail panel the host shows on hover, summarizing every bound slot at once.
_Avoid_: popup, hint, detail view, hover card

**Presentation core** (呈现核心):
The pure part of the plugin that turns readings, bindings, aliases, the ignore list and timestamps into value texts and the tooltip — with no device access and no host access.
_Avoid_: view layer, formatter, renderer

**Plugin shell** (插件壳):
The thin layer that speaks the host's plugin protocol and forwards to the presentation core. It holds no battery logic.
_Avoid_: adapter, bridge, wrapper

**Options dialog** (选项框):
The host-hosted configuration surface where the user makes slot bindings, sets aliases and edits the ignore list.
_Avoid_: settings panel, preferences, config UI
