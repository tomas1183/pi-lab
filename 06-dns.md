## Pi-hole and Unbound Stack

### Goal
Deploy Pi-hole and Unbound as containerized services to provide network-wide DNS filtering, recursive DNS resolution, and centralized DHCP management.

---

## Platform

- Raspberry Pi 5 (NVMe boot)
- Docker Engine (Host Networking Mode)
- Portainer CE
- Network: Host mode for DHCP discovery

---

## Architecture

DNS flow:
Client → Pi-hole (DHCP/DNS) → Unbound → Internet → Response

- **Pi-hole:** Handles DNS filtering, blocklists, and authoritative DHCP.
- **Unbound:** Performs recursive DNS resolution (no third-party upstream).
- **Network Mode:** `host` mode is utilized to allow Pi-hole to listen for DHCP broadcast packets and see individual client MAC addresses.

## Design Decisions

- **Host Mode:** Switched from bridge to host networking to enable DHCP server functionality and per-client visibility.
- **DHCP Authority:** Migrated DHCP from the Orbi router to Pi-hole to allow for Identity-based DNS group assignment.
- **IAM Groups:** Implemented "Least Privilege" DNS by segmenting devices into Computers, IoT, and Infrastructure groups.
- Used Docker for service isolation and portability

---

## Step 1 - Prepare Persistent Storage

Commands:
``` bash
mkdir -p ~/containers/pihole/etc-pihole
mkdir -p ~/containers/pihole/etc-dnsmasq.d
```

Result:
Directories created for persistent Pi-hole configuration and DNS settings.

---

## Step 2 - Deploy Stack in Portainer (Host Mode)

**Note:** The stack was redeployed using `network_mode: host` in the docker-compose configuration to allow the Pi-hole to act as the network's DHCP server.

Stack Name:
pihole

Compose Configuration:

```yaml
services:
  unbound:
    container_name: unbound
    image: mvance/unbound-rpi:latest
    restart: unless-stopped
    networks:
      dns_net:
        ipv4_address: 172.30.0.2

  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    hostname: framboise
    restart: unless-stopped
    network_mode: host
    shm_size: '256mb' # Prevents 'No space left on device' shared memory errors
    depends_on:
      - unbound
    cap_add:
      - NET_ADMIN # Required for DHCP functionality in host mode
    environment:
      TZ: "America/New_York"
      FTLCONF_dns_upstreams: "172.30.0.2#53"
      FTLCONF_webserver_api_password: "REDACTED"
      FTLCONF_webserver_port: 8080
      FTLCONF_dns_listeningMode: "all"
      DNSMASQ_LISTENING: "all" # Forces listening on all interfaces in host mode
    volumes:
      - /home/tomas683/containers/pihole/etc-pihole:/etc/pihole
      - /home/tomas683/containers/pihole/etc-dnsmasq.d:/etc/dnsmasq.d

networks:
  dns_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

Result:
Pi-hole and Unbound containers are operational with direct access to the host's network interfaces.

---

## Step 3 - Verify Container Status

Command:
``` bash
docker ps
```

Result:
- pihole → running
- unbound → running

---

## Step 4 - DHCP Migration

**Action:**
1. Disabled DHCP server on Netgear Orbi (AP Mode).
2. Enabled DHCP server within Pi-hole settings.
3. Configured static reservations for core infrastructure (.1 - .9) and fixed workstations (.10 - .99).

**Update — router since replaced (see `04-network.md`):** the Orbi was later replaced by a UniFi Dream Router 7, which also introduced VLAN segmentation (see `08-vlan-segmentation.md`). Pi-hole remains the DHCP authority for the main Internal LAN only — the DHCP migration described above still applies there. The newer VLANs (IoT, and any added since) are handled by the router's own DHCP server instead, with Pi-hole set only as their DNS resolver, not their DHCP source. This was a deliberate choice, not an oversight: there's no benefit to Pi-hole tracking hostnames for lower-trust networks it doesn't otherwise manage.

## Step 5 - DNS Validation (Local)

Command:
dig google.com @192.168.1.38

Observed:
- status: NOERROR
- valid IP returned

Result:
Successful DNS resolution.

Conclusion:
Pi-hole is responding on port 53 and correctly forwarding queries to Unbound.

---

## Step 6 - External Client Test

Command (Windows):
nslookup google.com 192.168.1.38

Result:
Successful DNS resolution from external client.

Conclusion:
Network devices can reach Pi-hole and receive valid DNS responses.

---

## Step 7 - Pi-hole Web Interface

URL:
http://192.168.1.38:8080

Result:
Dashboard accessible and query log updating in real time.

---

**Verification:**
Command:
ipconfig /all

Result:
DHCP Server confirmed as 192.168.1.38.

---

## Step 8 - Blocklist Configuration

**Current lists (updated as smart-TV/streaming devices were added to the network):**

- Hagezi Pro (general-purpose ad/tracker/malware blocklist)
- Perflyst Smart TV Blocklist + regex companion list
- Perflyst Amazon Fire TV Blocklist
- HaGeZi Samsung Native Tracker list

Action:
Updated gravity database.

Result:
Enhanced ad and tracker blocking across the network, with dedicated lists targeting smart-TV/streaming-device telemetry specifically (see Media-Devices group below) rather than relying on general-purpose lists alone.

---

## Step 9 - Identity & Group Management

**Groups actually configured (current):**
- **Internal-LAN:** assigned by subnet (`192.168.1.0/24`) — standard blocking for trusted workstations.
- **IoT-Network:** assigned by subnet (`192.168.10.0/26`) — the IoT VLAN as a whole.
- **Infrastructure:** the Pi itself and the household printer — excluded from aggressive blocking to avoid breaking anything these depend on.
- **Media-Devices:** individual smart TVs and an Amazon Fire TV Stick — aggressive blocking via the Perflyst/HaGeZi lists above, since these devices are especially chatty with ad/telemetry domains.

Group names were updated from an earlier, more generic scheme ("Computers"/"IoT"/"Infrastructure") to better match the household's actual device mix once multiple smart TVs needed their own dedicated blocking tier.

---

## Step 10 - Extending Filtering to Mobile Devices Away From Home (Tailscale DNS)

### Problem
Filtering only worked on the home network. A phone on cellular or public Wi-Fi used the carrier's or venue's DNS, so ads and trackers were not blocked once it left the house.

### Two different Tailscale features, easy to confuse
- **Exit node:** sends *all* of the phone's traffic through the home connection. It protects traffic on untrusted Wi-Fi and filters everything, but it is slower, uses more battery, and sends streaming video through the home uplink. If the Pi or home internet is down while it is selected, the phone has no internet.
- **A global nameserver in the tailnet's DNS settings:** sends *only DNS lookups* through the tunnel to the Pi-hole. Everything else goes out directly, so there is no speed or streaming cost. This was the right fit for ad blocking.

### Configuration (Tailscale admin console, DNS page)
- Added the Pi's tailnet address as a **global nameserver**.
- **Override DNS servers: on**, so devices actually use it instead of treating it as a suggestion.
- **Restrict to domain: off**, so it applies to every name, not just a private domain.
- **Use with exit node: on**, so DNS keeps going to the Pi-hole even if an exit node is selected later.
- The Pi's advertised subnet route and exit-node role were already approved, but are not needed for this; DNS rides the tailnet address alone.

### Verification
1. From the phone on cellular, opened a made-up, unique hostname in the browser. The lookup appeared in the Pi-hole query log, which proves the phone's DNS reaches the Pi-hole through the tunnel.
2. Opened a hostname that is *actually on the blocklist* (an ad-serving subdomain). It was blocked and logged as blocked.

### Gotchas
- **A bad first test:** the root domain I first picked loaded fine, because that root domain is not on the blocklists; only its ad-serving subdomains are. Check blocklist membership (`pihole -q <domain>`) before using a name as a "should be blocked" test.
- **Premature "it failed":** Pi-hole writes its query log to its database in batches, so a lookup made seconds ago may not show up yet. Wait about a minute before concluding a test failed.
- **No per-device attribution for remote clients:** Tailscale runs on the Pi in userspace networking inside the host network, so queries arriving over the tunnel show up in Pi-hole as the host's own loopback address rather than the phone's. The same masking idea as the bridge-versus-host lesson below, from a different cause.
- **Coverage limits:** it only works while the phone's Tailscale connection is up. If the Pi or home internet is down while it is connected, DNS lookups fail until Tailscale is turned off.

---

## Final Result

- Pi-hole running in Docker (Host Mode).
- Full per-device visibility in Query Logs.
- Authoritative DHCP managed by Raspberry Pi 5.
- Multi-tier DNS filtering active via IAM Groups.
- Ad blocking extended to a phone away from home through a Tailscale DNS nameserver, without routing all traffic through home.

---

## Lessons Learned

- **Bridge vs. Host:** Bridge networking masks client IPs behind the gateway; Host mode is required for full DHCP/DNS visibility.
- **DHCP Handoff:** Disabling the gateway DHCP before enabling the server DHCP prevents IP conflicts.
- **Pick the narrowest tool that solves the problem.** A DNS-only nameserver gave ad blocking on the road; an exit node would have worked too, at a real cost in speed, battery and streaming.
- **A test is only as good as its input.** A "should be blocked" name that is not on the blocklist, and a log read a few seconds too early, both produced false "it's broken" conclusions.
- **Logical Segmentation:** Organizing devices into groups significantly simplifies the management of "chatty" IoT devices without breaking functionality for main workstations.