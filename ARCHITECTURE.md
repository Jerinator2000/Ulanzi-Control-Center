# Architecture

This is a conceptual overview of a private personal installation, not an installation guide.

```mermaid
flowchart TD
    T[Twitch API / EventSub] --> B[Windows background process]
    D[Discord local integration] --> B
    S[Windows media sessions / Spotify] --> B
    G[Game detection / PresentMon] --> B
    ST[Steam] --> B
    H[Libre Hardware Monitor] --> B
    B --> A[AWTRIX 3 / Ulanzi TC001]
    C[Qt Control Center] <--> B
    E[Stream Deck plugin] <--> B
    P[Independent Windows power monitor] --> A
```

## Design decisions

The background process manages integrations, modes and display updates. The desktop UI and Stream Deck plugin exchange commands and status through local state files. The independent power monitor handles Windows session and power events.

The GUI is packaged as a Windows executable with its own icon; the background process remains Python-based. The packaged GUI was adapted to the actual data location used by Microsoft Store Python.

The installation supports a local Wi-Fi display connection while a separate wired 5G connection is used for internet traffic. Windows connection policy was adjusted and switching was tested in both directions.

No credentials, private addresses, source code or executable files are included in this repository. This is a high-level description, not a security audit or a claim of production readiness.
