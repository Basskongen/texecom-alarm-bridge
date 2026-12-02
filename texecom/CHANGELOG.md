# Changelog

## 1.0.16

- Premier Elite 64: the event log is read from the panel's memory (500 events), so earlier
  events are there after a restart, and zone names, areas and wiring are read from memory
  when `use_connect` is off. The app works on this model without Connect.
- `Sync panel clock` writes the clock where the panel itself says it keeps it, the way
  the manufacturer's PC software does. This works on any model that answers, also with
  `use_connect` off.

## 1.0.15

- The app now asks the panel where it keeps its live data (a table of addresses the panel
  itself holds) instead of using addresses that only fit the Premier Elite 88. Outputs,
  battery/mains faults, engineer on site, the keypad display with its LEDs and the area
  status are read from memory on other models too. Confirmed on a Premier Elite 64
  (V5.00.03); the Premier Elite 88 reads the same addresses as before.
- The keypad card shows the display at once on those models: the app no longer has to
  search for it after every start.
- On models other than the Premier Elite 88 the event log and setting the clock still go
  through Connect, so keep `use_connect` on there (changed in 1.0.16).
- If a panel has no such table the app works as in 1.0.14.

## 1.0.14

- The alarm sensor of a zone now says what kind of alarm it is: `Fire` for fire zones and
  `Intruder` for intruder zones, instead of `Problem`. Other zone types are unchanged.
  Norwegian is included (`Brann`, `Innbrudd`).
- Fixed: `Battery charging current` was unknown with `use_connect` off. It is now read
  from the panel's memory in that case.

## 1.0.12

- New option `panel_model`: `premier_elite_88` reads everything from the panel's memory
  as before, `other` uses Connect for area status, display and clock, `auto` (default)
  decides by the model the panel reports.

## 1.0.11

- Fixed: the area flags are 72, not 73; asking for one more made the panel refuse the
  request and then stop answering, so the area status stayed unknown with 1.0.9 and 1.0.10.
  Should a panel refuse a request, the flags are read in smaller requests.

## 1.0.10

- The area flags are read in smaller requests when the panel refuses a large one.

## 1.0.9

- Panels other than the Premier Elite 88 (for example the Elite 64) keep the keypad
  display, the clock and the area flags at other places in memory. On those models the
  app now takes area status, the display and the clock from the panel's Connect
  commands, so the alarm panel, the area sensors and the keypad card work. Outputs,
  system faults and the keypad LEDs stay unavailable there until mapped.
- Fixed: on such a panel the areas could show as armed while disarmed.

## 1.0.8

- Diagnostics: administrators can read panel memory through the integration
  (websocket command `texecom/read_memory`), to map panels with another memory layout.

## 1.0.7

- One diagnostics line in the log at start (panel model, raw display bytes, log pointer),
  to tell panels with another memory layout apart. When the display reads empty, the
  app looks for the display text in the panel's memory and logs where it is.

## 1.0.6

- A memory read the panel does not answer in time is sent once more before it counts
  as a failure, so a slow panel no longer drops the connection during start-up.
- The log says which command got no reply.
- The network search runs only when nothing answers on the panel's address.

## 1.0.5

- Fixed: with `host` left empty, Home Assistant could not create the panel's entities.
- After the panel is found on the network, the app connects within seconds instead of
  waiting a minute.

## 1.0.4

- Fixed: the app still refused to start without `host`.

## 1.0.3

- `host` is optional: left empty, the app looks for the panel on the network Home
  Assistant is on.

## 1.0.2

- Fixed a bug in the UDL passcode check.

## 1.0.1

- New option `find_panel` (on by default): if the panel does not answer on `host`, the
  app looks for it on the local network and remembers where it was found. Useful when
  the panel gets its address from DHCP.

## 1.0.0

- First release.
