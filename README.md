# Solar Heritage Kiosk

**Mexican patent MX 321931 B** · co-invented by Vicente Guevara Ayala and Gustavo Guevara Ayala · granted July 2014

A solar-powered, coin-operated street kiosk that shows **3D historical reconstructions of the exact place where
it stands**, at different points in time. A visitor inserts a coin, looks at the screen and turns the kiosk around
to see what the street, building or square in front of them looked like years or centuries ago.

It brings together two worlds I come from: **architecture** (historical buildings and their reconstruction) and
**engineering** (embedded Linux, hardware and power design).

## How it works

```mermaid
flowchart LR
    SUN[Solar cell<br/>top of a 3 m pole] --> CC[Charge controllers]
    CC --> CPU[Mini CPU<br/>embedded Debian Linux]
    COIN[Coin acceptor] -->|coin inserted| CPU
    KNOB[Rotary button] -->|browse content| CPU
    CPU --> LCD[10-inch LCD<br/>at eye level]
    CPU <-->|Wi-Fi| NET[Content updates]
```

1. **Power:** a solar cell at the top of a 3-meter tubular structure feeds the electronics through charge
   controllers. No connection to the electrical grid is needed.
2. **Start:** the visitor inserts a coin; the coin acceptor signals the CPU, which starts the multimedia session.
3. **Explore:** the housing **rotates 360° horizontally**, so the visitor can point it in different directions,
   and a **rotary button** switches between reconstructions and dates.
4. **End:** after a set time the session ends and the screen invites the visitor to insert another coin.

## Hardware

| Component | Role |
|---|---|
| Mini CPU running **Debian Linux** | Dedicated embedded device: runs the content player, reads the coin acceptor and the rotary button |
| 10" LCD screen | Shows the 3D reconstructions at the normal height of the human eye |
| Coin acceptor | Starts each paid session |
| Rotary button | Browses content clockwise or counter-clockwise |
| Solar cell + charge controllers | Off-grid power, mounted at the top of the pole |
| Wi-Fi | Connectivity of the mini CPU |
| Rotating housing + rectangular inner frame | Protects the electronics; only the coin slot and the button are exposed |

## Design details

- **Cable protection:** the 360° rotation is limited by a small mechanical stop at the base, so the internal cable
  that runs from the rotating unit up to the charge controllers can't coil and break.
- **Weather and vandalism:** all electronics are screwed to an inner rectangular frame inside a protective housing;
  users can only touch the coin slot and the rotary button.
- **Self-contained:** solar power plus an embedded Linux device means it can be installed anywhere with sunlight,
  with no grid connection.

## Status

Built as a prototype and installed in the field for a short period. Work continues on improving it with newer
technologies.

## Public records

| Record | Link |
|---|---|
| Granted patent **MX 321931 B** (IMPI, Gazette of July 2014) | IMPI public search (SIGA): search for `MX/a/2011/004362` or holder "Guevara Ayala" |
| Application **MX/a/2011/004362**, filed 2011-04-26 | Same IMPI record (SIGA) |
| Published application **MX2011004362 (A)**, 2012-10-26, English abstract | [Espacenet (European Patent Office)](https://worldwide.espacenet.com/patent/search/family/047831156/publication/MX2011004362A?q=pn%3DMX2011004362A) |
| Same publication, bibliographic record in Spanish | [LATIPAT — Espacenet Latin America](https://lp.espacenet.com/publicationDetails/biblio?DB=lp.espacenet.com&II=0&ND=3&adjacent=true&locale=es_LP&FT=D&date=20121026&CC=MX&NR=2011004362A&KC=A) |

Official title: *Electromechanical device for receiving coins and displaying multimedia data and information based
on the user requests and using solar energy.*
