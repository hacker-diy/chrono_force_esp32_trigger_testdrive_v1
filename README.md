# Chrono Force ESP32 Trigger Testdrive v6 default 3s

This test build has a fixed default trigger delay of 3 seconds.

There is no trigger menu, no hidden tap area, and no visible SET button.

Behavior:
- Stop before 3 seconds: stopwatch stops, nothing is sent to ESP32.
- Stop at/after 3 seconds: the real displayed stopwatch value is sent to `http://192.168.4.1/api/chrono/trigger`.

Changed files from v5: README.md and static/js/main.3f75abdc.chunk.js.
