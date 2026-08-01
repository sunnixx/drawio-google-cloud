# Google Cloud drawio Styles

Copy these style strings verbatim. Coordinates are placeholders.

## Container hierarchy

GCP diagrams nest **Organization → Folder → Project → VPC network → Region → Zone → Subnet**. Each level gets a distinct border so nesting is readable without labels:

| Level | Border | Fill | Style |
|-------|--------|------|-------|
| Organization | solid grey `#5F6368` 2px | white | outermost boundary |
| Folder | solid grey `#9AA0A6` 2px | `#FAFAFA` | inside the org; carries org policy + hierarchical firewall policy |
| Project | solid blue `#4285F4` 2px | `#F8FBFF` | one per project, always inside a folder |
| VPC network | solid green `#34A853` 2px | `#F6FBF7` | inside the project that owns it |
| Region | dashed grey `#9AA0A6` | none | inside the VPC (subnets are regional) |
| Zone | dashed light-blue `#AECBFA` | none | inside the region |
| Subnet | dashed green `#34A853` | white | inside the zone/region |
| Global edge band | dashed `#DADCE0` | `#F1F3F4` | Google-managed global services |

### Organization

```xml
<mxCell id="org" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#5F6368;strokeWidth=2;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>
<mxCell id="org-l" value="&lt;font style=&quot;font-size:14px;color:#5F6368;&quot;&gt;&lt;b&gt;Google Cloud Organization · example.com&lt;/b&gt; — folder: /Production&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;spacingLeft=12;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y+8" width="1200" height="22" as="geometry"/>
</mxCell>
```

### Folder

Attach the policies the folder actually carries to its label — that is why the layer is drawn.

```xml
<mxCell id="fldr-x" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FAFAFA;strokeColor=#9AA0A6;strokeWidth=2;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>
<mxCell id="fldr-x-l" value="&lt;font style=&quot;font-size:12px;color:#5F6368;&quot;&gt;&lt;b&gt;Folder · /Production&lt;/b&gt; — hierarchical firewall policy · org policy: disableServiceAccountKeyCreation&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;spacingLeft=10;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y+6" width="1200" height="20" as="geometry"/>
</mxCell>
```

### Project

```xml
<mxCell id="prj-x" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#F8FBFF;strokeColor=#4285F4;strokeWidth=2;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>
<mxCell id="prj-x-l" value="&lt;font style=&quot;font-size:12px;color:#1A73E8;&quot;&gt;&lt;b&gt;Project · prj-net-hub&lt;/b&gt; — Shared VPC host project&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;spacingLeft=10;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y+6" width="1200" height="20" as="geometry"/>
</mxCell>
```

### VPC network (with badge icon)

```xml
<mxCell id="vpc-x" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#F6FBF7;strokeColor=#34A853;strokeWidth=2;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>
<mxCell id="vpc-x-i" value="" style="sketch=0;html=1;aspect=fixed;strokeColor=none;shadow=0;dashed=0;fillColor=#34A853;shape=mxgraph.gcp2.virtual_private_cloud;" vertex="1" parent="1">
  <mxGeometry x="X+10" y="Y+6" width="26" height="24" as="geometry"/>
</mxCell>
<mxCell id="vpc-x-l" value="&lt;font style=&quot;font-size:12px;color:#188038;&quot;&gt;&lt;b&gt;vpc-hub&lt;/b&gt; · custom mode · 10.10.0.0/16 · global routing ON&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;" vertex="1" parent="1">
  <mxGeometry x="X+43" y="Y+6" width="900" height="22" as="geometry"/>
</mxCell>
```

### Region and zone

```xml
<mxCell id="region" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#9AA0A6;dashed=1;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>
<mxCell id="region-l" value="&lt;font style=&quot;font-size:11px;color:#5F6368;&quot;&gt;&lt;b&gt;Region · us-central1&lt;/b&gt;&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;spacingLeft=8;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y+4" width="400" height="18" as="geometry"/>
</mxCell>

<mxCell id="zone-a" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#AECBFA;dashed=1;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="200" as="geometry"/>
</mxCell>
<mxCell id="zone-a-l" value="&lt;font style=&quot;font-size:10px;color:#1A73E8;font-style:italic;&quot;&gt;zone us-central1-a&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;spacingLeft=8;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y+4" width="300" height="16" as="geometry"/>
</mxCell>
```

### Subnet (always show name + CIDR)

```xml
<mxCell id="sn-x" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#34A853;dashed=1;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="400" height="160" as="geometry"/>
</mxCell>
<mxCell id="sn-x-l" value="&lt;font style=&quot;font-size:10px;&quot;&gt;&lt;b&gt;snet-mgmt-a&lt;/b&gt; · 10.10.0.0/24&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;spacingLeft=8;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y+4" width="390" height="18" as="geometry"/>
</mxCell>
```

### Global edge band (Google-managed global services)

```xml
<mxCell id="edge" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#F1F3F4;strokeColor=#DADCE0;dashed=1;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="170" as="geometry"/>
</mxCell>
```

### NCC hub bar (full-width blue bar between hub and spokes)

```xml
<mxCell id="ncc" value="" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#4285F4;strokeColor=#4285F4;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="48" as="geometry"/>
</mxCell>
<mxCell id="ncc-i" value="" style="sketch=0;html=1;aspect=fixed;strokeColor=none;shadow=0;dashed=0;fillColor=#FFFFFF;shape=mxgraph.gcp2.cloud_network;" vertex="1" parent="1">
  <mxGeometry x="X+890" y="Y+6" width="38" height="36" as="geometry"/>
</mxCell>
<mxCell id="ncc-l" value="&lt;font style=&quot;font-size:13px;color:#FFFFFF;&quot;&gt;&lt;b&gt;Network Connectivity Center — hub &amp;quot;ncc-hub&amp;quot;&lt;/b&gt; · VPC spokes&lt;/font&gt;" style="text;html=1;align=left;verticalAlign=middle;strokeColor=none;fillColor=none;" vertex="1" parent="1">
  <mxGeometry x="X+940" y="Y+10" width="1100" height="28" as="geometry"/>
</mxCell>
```

Use the same bar with the label "VPC Network Peering" or "Cloud Router / shared VPC" if the topology isn't NCC-based.

### VPC Service Controls perimeter

A security boundary, not a network container — draw it as an outline *over* the projects it covers (no fill, so the projects stay readable) and list the restricted APIs on the label. The only things allowed to cross it are ingress/egress rules or access levels; label every crossing.

```xml
<mxCell id="vpcsc-x" value="" style="rounded=1;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#EA4335;strokeWidth=2;dashed=1;dashPattern=10 6;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="W" height="H" as="geometry"/>
</mxCell>
<mxCell id="vpcsc-x-l" value="&lt;font style=&quot;font-size:10px;color:#C5221F;&quot;&gt;&lt;b&gt;VPC Service Controls perimeter&lt;/b&gt; · all supported APIs restricted · ingress rule: prj-ops only&lt;/font&gt;" style="text;html=1;align=right;verticalAlign=middle;strokeColor=none;fillColor=none;spacingRight=8;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y-18" width="W" height="16" as="geometry"/>
</mxCell>
```

### On-premises (dashed grey, outside the org)

```xml
<mxCell id="onprem" value="" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FAFAFA;strokeColor=#5F6368;strokeWidth=2;dashed=1;verticalAlign=top;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="230" height="380" as="geometry"/>
</mxCell>
```

## Flow edges by traffic class

Each color is a distinct trust/traffic class — never reuse one for a different meaning.

### Inbound public traffic — black solid

```
endArrow=classic;html=1;rounded=0;endFill=1;strokeWidth=2;strokeColor=#202124;
```

### Egress via Cloud NAT — green dashed

```
endArrow=classic;html=1;rounded=0;endFill=1;dashed=1;strokeColor=#34A853;strokeWidth=2;
```

### East-West between spokes — red dashed, pattern 8 8

```
endArrow=classic;startArrow=classic;startFill=1;html=1;rounded=0;endFill=1;dashed=1;dashPattern=8 8;strokeColor=#EA4335;strokeWidth=2;
```

### Private Google Access / Private Service Connect — blue dashed, pattern 12 12

```
endArrow=classic;startArrow=classic;startFill=1;html=1;rounded=0;endFill=1;dashed=1;dashPattern=12 12;strokeColor=#1A73E8;strokeWidth=2;
```

### Dedicated / Partner Interconnect (primary hybrid) — amber thick solid

```
endArrow=classic;startArrow=classic;startFill=1;html=1;rounded=0;endFill=1;strokeColor=#F9AB00;strokeWidth=4;
```

### HA VPN (backup hybrid) — amber dashed, pattern 6 6

```
endArrow=classic;startArrow=classic;startFill=1;html=1;rounded=0;endFill=1;dashed=1;dashPattern=6 6;strokeColor=#F9AB00;strokeWidth=2;
```

### Analytics / BI data pipeline — purple solid

```
endArrow=classic;html=1;rounded=0;endFill=1;strokeColor=#A142F4;strokeWidth=2;
```

Use for the one-way flow of events and telemetry into the warehouse (Pub/Sub → Dataflow → BigQuery → Looker). It is deliberately not the green storage colour — this is a traffic class, not a service family.

### Identity federation (SAML / OIDC) — grey dashed, pattern 4 4

```
endArrow=classic;html=1;rounded=0;endFill=1;dashed=1;dashPattern=4 4;strokeColor=#5F6368;strokeWidth=2;
```

### NCC spoke attachment (structural, not traffic) — grey thick, no arrowhead

```
endArrow=none;html=1;rounded=0;strokeColor=#5F6368;strokeWidth=3;
```

## Numbered step badges

Short arrows can't carry a text label. Use numbered badges on the traffic path instead and explain the numbers once in the legend — this keeps the canvas clean and makes the flow narratable.

```xml
<mxCell id="b1" value="1" style="ellipse;whiteSpace=wrap;html=1;fillColor=#202124;strokeColor=none;fontColor=#FFFFFF;fontSize=11;fontStyle=1;" vertex="1" parent="1">
  <mxGeometry x="X" y="Y" width="20" height="20" as="geometry"/>
</mxCell>
```

Color the badge to match its flow class (`#202124` inbound, `#34A853` egress, `#F9AB00` hybrid, `#EA4335` east-west, `#A142F4` analytics). Two-digit badges need `width`/`height` 22 and `fontSize=10` or the numeral clips.

## Edge label (white tag on a line)

```xml
<mxCell id="lbl-x" value="&lt;font style=&quot;font-size:9px;&quot;&gt;Private Google Access&lt;/font&gt;" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;fillColor=#FFFFFF;strokeColor=none;" vertex="1" connectable="0" parent="<edge-id>">
  <mxGeometry relative="1" as="geometry"><mxPoint as="offset"/></mxGeometry>
</mxCell>
```

## Routing — pin both ends, then force waypoints

Anchor each edge with explicit exit/entry points so it leaves and enters where you intend, and add waypoints for anything that isn't a straight line:

```xml
<mxCell id="f-x" style="endArrow=classic;html=1;rounded=0;endFill=1;strokeWidth=2;strokeColor=#202124;exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;" edge="1" parent="1" source="src-id" target="dst-id">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="1215" y="850"/>
      <mxPoint x="1435" y="850"/>
    </Array>
  </mxGeometry>
</mxCell>
```

`exitX/exitY` and `entryX/entryY` are fractions of the source/target bounding box (`0,0` = top-left, `1,1` = bottom-right). Without them drawio picks its own side and the line will cut through neighbouring cells.
