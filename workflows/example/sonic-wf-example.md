# Example workflow

A minimal workflow that shows how to use the library: a SOC Manager browses the catalogue, and the Monitored Infrastructure sends a copy of its telemetry to the Telemetry Parser.

Copy this file to start your own workflow.

```plantuml

' Uncomment the next line to show only the components that take part in the workflow
' hide unlinked

!includeurl https://raw.githubusercontent.com/sonic-eu/workflows-uml/refs/heads/main/templates/palette.puml
!includeurl https://raw.githubusercontent.com/sonic-eu/workflows-uml/refs/heads/main/templates/theme.puml

' actors first, so they appear on the left
SONIC_ACTOR(SOCMgr, "SOC\nManager")

!includeurl https://raw.githubusercontent.com/sonic-eu/workflows-uml/refs/heads/main/templates/components-marketplace.puml
!includeurl https://raw.githubusercontent.com/sonic-eu/workflows-uml/refs/heads/main/templates/components-soc-generic.puml

== Step ==

SOCMgr -> UI : Browse catalogue
MI -[#FLOW_F1]> TP : Telemetry (copy)

SONIC_FLOW_LEGEND()

```
