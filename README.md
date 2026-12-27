# PHANTOM

Network traffic analysis and packet inspection practice for security training.

Part of [Darknode](https://darknode.ai)'s team training.

## Features

PHANTOM is a browser-based network traffic analyzer inspired by Wireshark, built entirely in vanilla JavaScript with no dependencies. It works on built-in sample packets: it does not capture traffic, and the dashboard's connections and bandwidth are randomly generated.

### 8 Analysis Tabs

- **Dashboard** -- Connection monitor, protocol distribution chart, top talkers, bandwidth gauge
- **Capture** -- Sample capture, hex viewer, protocol filtering, packet search. Importing a PCAP file only checks its format; the packets shown are still the sample ones
- **Protocol Dissector** -- Layer-by-layer packet breakdown (Ethernet, IP, TCP/UDP, HTTP/DNS/TLS), interactive tree view
- **Flow Analysis** -- TCP session reconstruction, conversation pairs, data volume, state tracking
- **Anomaly Detection** -- Beaconing detection, DNS tunneling patterns, DGA domain identification, unusual port activity
- **DNS Inspector** -- Query/response log, DGA scoring, query type distribution, TTL analysis
- **TLS/SSL** -- Certificate chains, cipher suites, JA3 fingerprints
- **Statistics** -- Packet size histogram, protocol hierarchy, endpoint matrix, I/O graph

### Key Capabilities

- 50 realistic sample packets across 6 protocols (TCP, UDP, DNS, HTTP, TLS, ICMP)
- Color-coded protocol display (TCP blue, UDP green, DNS yellow, HTTP orange, TLS purple, ICMP cyan)
- Classic hex dump viewer with selectable field highlighting
- Inline CSS that follows the host page's theme variables
- ES module with `renderPhantom(container)` and `cleanupPhantom()` exports
- Zero external dependencies

## Usage

PHANTOM is designed to run inside the Darknode web platform. It can also be imported as a standalone ES module:

```js
import { renderPhantom, cleanupPhantom } from './phantom.js';
renderPhantom(document.getElementById('app'));
```

## License

MIT -- see [LICENSE](LICENSE) for details.

---

Built by [Darknode](https://darknode.ai)
