## Case Study: WAN Instability Investigation (Status: Resolved, and My Own Conclusion Was Partly Wrong)

### Note on status
This one started as an evidence-backed case for an ISP escalation and ended as a correction of my own conclusion: much of what the router reported as WAN failures turned out to be noise from its own health check. Kept in full, because the investigation, and the correction, are the real value here. See the update section near the end.

---

### The pattern
Starting mid-August, the WAN connection (Verizon Fios, on the UniFi Dream Router 7's WAN1 port) began dropping intermittently and self-resolving within seconds to tens of seconds. First noticed as isolated blips days apart; by the third occurrence, the UDR7 itself had escalated it to a high-severity recurring alarm on its own — not something flagged manually, the platform's own pattern-detection kicked in once it crossed a threshold.

### First response: add a monitor — then find the monitor was lying
Added an uptime monitor pinging a public address every 30 seconds, tuned so a single transient blip wouldn't alert but a real outage would. During an unrelated routine health check weeks later, found its **retry count had been misconfigured** — set to 20 retries instead of the intended 3. At the configured retry interval, that meant the monitor needed over six minutes of continuous, unbroken failure before it would ever alert.

Every outage observed up to that point had been under two minutes. **The monitor had been silently incapable of catching a single one of them.** Corrected the retry count — but this was the first real lesson of the investigation: a monitoring tool existing and looking "configured" is not the same as it actually being capable of catching the thing it was built for. The fix was simple; the miss had been sitting there undetected for weeks.

### Ruling out the home side
Before escalating to the ISP, checked what was actually controllable: the UDR7's own per-port error counters for that WAN port. Zero receive errors, zero transmit errors — no CRC or frame corruption, which is what a damaged cable or bad connector typically produces. That result pointed away from a simple physical fault on the home end and toward something upstream - either Verizon's local network, or the ONT (the fiber-to-Ethernet box Verizon supplies and controls) rather than anything on the home side.

### A frequency jump that changed the investigation's posture
One night, three separate outage/recovery cycles happened inside a single 35-minute window — a sharp jump from the prior roughly-daily cadence. At that point this stopped being a "monitor and see" situation and became something worth building a documented case around before calling the ISP, rather than just reporting "it's been dropping sometimes."

### Full-session tracking and a timeline-based root-cause argument
Ran a multi-hour overnight tracking pass capturing every flap with exact timestamps and durations. The result: 11 distinct outages, all clustered inside a roughly 107-minute window during peak evening usage hours, followed by several hours of completely clean connectivity afterward. The longest single outage was under 40 seconds; most were in the single digits.

That clustering pattern was itself the argument: a physically damaged cable or loose connector tends to fail constantly, or specifically when physically disturbed — not on a schedule tied to time of day. A tight cluster during peak-usage hours, followed by total silence overnight, points toward something load-dependent further upstream (shared local infrastructure, or the optical equipment itself), not a simple bad wire in the house. Combined with the clean error counters from earlier, this became the core of the case for an ISP-side investigation rather than a truck-roll to check house wiring.

### Written up and escalated
Compiled the full timeline, the error-counter evidence, and a specific, non-generic list of questions for the ISP (optical signal power levels on their equipment, their own line-side diagnostics — not "please reset my router") into a report for Verizon, referencing the UDR7's exact recurring alarm signature (its 'WAN failed multiple times' escalation). This reframes the ask from "something feels off" into "here's the data, please check these two specific things."

### It recurred again afterward
The same signature reappeared about two weeks later: four more flap cycles within roughly twenty minutes, surfaced that time through an actual symptom (streaming buffering) rather than a proactive check. Verified Wi-Fi and the relevant streaming service's own status page first — both clean — before confirming via the UDR7's own alarm log that this was the same recurring WAN issue, not something new. **Notably, the ping-based monitor missed all four of these too, even after being corrected** — reinforcing that for this specific failure mode, the UDR7's own alarm/event log is the authoritative source, and the lightweight ping monitor is only a secondary convenience check, not something to rely on for this particular problem.

---

## Update: The Alarms Were the Problem, Not the Line

### What I found later
The router's own alarm log was the evidence I had trusted most, so I looked at what actually produced those alarms. Its WAN health check (an SLA profile) probed a **single** public address every few seconds, with tight limits (1% packet loss, 50 ms latency, 10 ms jitter) and tripped on *any one* of them. A single probe target plus a jitter limit that tight can flag ordinary evening noise as a "WAN failed" event.

### The fix
Gave the health check three independent public targets, loosened the latency and jitter limits (100 ms and 25 ms), and required a majority of targets to fail before raising an alarm.

### What happened next
- **No router alarms for about two weeks.** The alarm list is empty, archived ones included, and no WAN-looking symptoms came up.
- **One outage on the independent ping monitor** during that time: a roughly two-minute drop that lined up exactly with the router's own boot time, which I confirmed from its uptime. It was a reboot for a firmware update, not the ISP line. An earlier outage turned out to be the same kind of event.
- **Another "WAN" symptom was not the WAN at all.** A streaming-buffering complaint came from a TV stuck on a weaker access point; forcing it to reconnect fixed it, with no WAN alarms in that window.

### Honest limits
The ping monitor needs about 90 seconds of continuous failure before it records an outage, so sub-90-second blips are invisible to it. "Resolved" here means two weeks with no alerts and no symptoms, not a proof that nothing ever drops. The monitoring stays in place.

---

## Lessons Learned

- **A monitor that exists is not the same as a monitor that works.** The retry-count misconfiguration sat silently wrong for weeks; only an unrelated routine check caught it. Any alerting threshold is worth occasionally testing against a known event, not just set-and-forget.
- **Clean error counters are themselves a finding, not a dead end.** Ruling out the home side with concrete data (zero rx/tx errors) is what turns "my internet drops sometimes" into an actionable, specific ISP escalation.
- **Timing patterns carry real diagnostic weight.** A tight cluster during peak hours, followed by total quiet, argues for a load-dependent upstream cause in a way that a vague "it happens sometimes" complaint never could.
- **When two monitoring sources disagree, check what each one is actually measuring before choosing a winner.** I first trusted the router's alarm log over a ping monitor. Later I found those alarms came from a single-target probe with tight thresholds, so they were reporting probe noise as outages. Test the probe, not just the pipeline.
- **Be willing to overturn your own written conclusion.** The original write-up argued for an ISP escalation. The follow-up evidence changed the picture, so the document says so plainly.
