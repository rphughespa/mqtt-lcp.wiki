# MQTT-LCP Messages: Fastclock

## Fastclock Message

The "FASTCLOCK" message is published to allow other nodes to synchronize their clocks, both realtime and fast time. The time data is contained within the metadata tag.  There is a "current" (real) time data area and a "fastclock" data area for the fast time. Additionally, the fast to real time data update ratio is published.

Since the fastclock can be paused, the "state" tag reports whether the fast clock is running, "run", or stopped, "stopped".

Example:

Topic: `dt/trains/registry/mqtt-registry/fastclock`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1590338228, "session-id": "dt1590338228", 
"node-id": "mqtt-registry", "state": {"reported": "run"}, 
"metadata": {
"current": {"epoch": 1590338228, "year": 2020, "month": 5, "day": 24, "hour": 12, "minutes": 37, "seconds": 8}, "fastclock": {"epoch": 1590338272, "year": 2020, "month": 5, "day": 24, "hour": 12, "minutes": 37, "seconds": 52, "ratio": 4}}}}
`<br />