# drawio-google-cloud

A [Claude Code](https://claude.com/claude-code) skill for creating professional Google Cloud (GCP) architecture diagrams as native `.drawio` files.

It generates real mxGraphModel XML using the official `mxgraph.gcp2` icon set, with proven layout conventions:

- org / project / VPC / region / zone container nesting
- hub-and-spoke via Network Connectivity Center or Shared VPC
- Cloud Armor + global ALB edge/perimeter stacks
- hybrid connectivity (Dedicated/Partner Interconnect, HA VPN)
- traffic-flow color coding and orthogonal routing

## Install

```bash
git clone https://github.com/sunnixx/drawio-google-cloud.git ~/.claude/skills/drawio-google-cloud
```

Then just ask Claude Code to draw a GCP architecture — the skill triggers automatically.

## Contents

| Path | What it is |
|---|---|
| `SKILL.md` | The skill itself: workflow, XML structure, rules |
| `references/icons.md` | `mxgraph.gcp2` shape names by service |
| `references/styles.md` | Style strings for nodes, containers, edges |
| `references/layout-patterns.md` | Canonical layouts (landing zone, hub-and-spoke, …) |
| `references/google-guidance.md` | GCP architecture guidance behind the patterns |
| `assets/example-landing-zone.drawio` | Complete worked example |

## License

MIT
