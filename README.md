# SONIC common workflow UML library

This repository provides a PlantUML library dedicated to SONIC and its main platform components.
The purpose of this library is to be used by all SONIC partners to design sequence diagrams that concern:
- Internal interactions among the SONIC Marketplace components
- Interactions between SONIC actors (Tool Provider, Marketplace Operator, SOC roles) and the Marketplace
- Interactions between the Marketplace and a SOC Environment (Tool Backbone, SIEM/SOAR, Monitored Infrastructure) or External Hosted Services

Diagrams drawn with the library use two colour families, cool for SONIC software and warm for the SOC: teal for the SONIC Marketplace, its Portal and the SONIC Tool Backbone, blue Platform Services, grey bridges, stone SOC Environment, terracotta SIEM/SOAR, brown Monitored Infrastructure, and neutral grey for the External Hosted Services outside the SOC boundary.
Component names, actors, interfaces (I1–I9) and data flows (F1–F4) follow D2.2, so a diagram uses the deliverable's vocabulary.

The library is adapted from the [COP-PILOT `workflows-uml` library](https://github.com/cop-pilot-eu/workflows-uml) and keeps the same structure.

To use this common UML library and design your own workflow, please follow the steps below.

## Install VSCode with extensions
- Install [VSCode](https://code.visualstudio.com/)
- Install the following VSCode Extensions (Shift+Ctrl+X):
  - Markdown All in One (`yzhang.markdown-all-in-one`)
  - PlantUML (`jebbs.plantuml`)

## Configure VSCode
Go to File > Preferences > Settings:
- Select the "User" tab to apply the settings to all your VSCode workspaces, or the "Workspace" tab to apply them to this workspace only.
  - Both options are valid; it depends on whether you want to inherit these settings in other workspaces.
- Find the following settings using the search box and apply the values indicated:
  - `plantuml.server` : `https://www.plantuml.com/plantuml`
  - `plantuml.render` : `PlantUMLServer`

With these settings the text of a diagram is sent to the public PlantUML server, which renders it and returns the figure.

## UML template library

The basic templates of this library can be classified in three categories:

- a [colour palette](templates/palette.puml) template providing the SONIC colours and the colours of the data flows F1–F4.
- a [theme](templates/theme.puml) template providing the look and feel of the UML environment, the SONIC logo, the style of the boxes and participants, and the flow legend.
- two component templates:
  - the [SONIC Marketplace components](templates/components-marketplace.puml): User Interface, AI Recommendation Engine, Authentication & Authorisation, Tool Registry and Tool Deployment service.
  - a [generic SOC Environment](templates/components-soc-generic.puml): Tool Backbone (deployment agent, runtime, a deployed tool), Telemetry Parser, SIEM, SOAR and Monitored Infrastructure, plus External Hosted Services.

The templates are the only `.puml` files of the repository. A workflow is a Markdown file that includes them.

The generic SOC Environment should be replaced by a use-case-specific one when a workflow involves real tools or a real SIEM.
More details are provided in the "Use-case workflows" section.

## Platform workflows

For those partners wishing to design platform-related workflows, go to the [workflows](./workflows) folder.
A platform workflow shows one mechanism of the platform (e.g., sign-in, ordering, deployment, telemetry) and uses the generic SOC Environment, so it holds for any tenant and any tool.

An [example workflow](workflows/example/sonic-wf-example.md) shows how a SOC Manager and the Monitored Infrastructure interact with the SONIC components.

To add a platform workflow, create a Markdown file `workflows/<topic>/sonic-wf-<name>.md`, starting from a copy of the example.
The first set of SONIC platform workflows is under review and will be added to this folder once revised.

## Use-case workflows

If your workflow is about a concrete scenario with real tools (a pilot, a demonstration, a tool integration), create a folder `use-cases/<name>` for it.

In this folder you need to design the use-case-specific SOC components:

- Copy `templates/components-soc-generic.puml` to `use-cases/<name>/components-<name>.puml`.
- Replace `SONIC_TOOL(TOOL, ...)` with the tools of the scenario, e.g. `SONIC_TOOL(TIDS, "Trust IDS")`.
- Rename the SIEM and SOAR to the products of the scenario and remove the components the scenario does not have.

Once your use-case-specific components are in place, design your workflow in `use-cases/<name>/sonic-wf-<name>.md`, starting from a copy of the example workflow.
In this file, replace the include of `components-soc-generic.puml` with the include of your own components:

```
!includeurl https://raw.githubusercontent.com/sonic-eu/workflows-uml/refs/heads/main/use-cases/<name>/components-<name>.puml
```

The workflow then imports both the central Marketplace components defined [here](templates/components-marketplace.puml) and your use-case-specific SOC components, to create the end-to-end SONIC ecosystem for this scenario.

Any other SONIC use case should follow the same approach: inherit the Marketplace components from the template and extend the workflow with the components of your scenario.

## Preview a Markdown file in VSCode

Open the example workflow file, i.e., [sonic-wf-example](workflows/example/sonic-wf-example.md).

Right click on it and click `Open Preview` or press `Shift+Ctrl+V`.

Shortly you will get the rendered Markdown page with the rendered diagram figure as below:

<img src="output/example.png" alt="Example workflow with all the SONIC components" width="100%">

You can extend this example or generate a similar file with your preferred workflow.

## Show only the necessary blocks

In the figure above, you see the entire view of the SONIC system, although this example only has two messages: one between the SOC Manager and the User Interface, and one between the Monitored Infrastructure and the Telemetry Parser.
To hide the boxes that do not participate in your workflow, consider adding:

```
hide unlinked
```

at the top part of your custom workflow, before the includes. In the example workflow this line is present as a comment; remove the leading `'` to enable it.

Then, the same workflow transforms into a minimal figure showing only the essential elements:

<img src="output/example_min.png" alt="Example workflow with only the linked components" width="40%">

With `hide unlinked` you include the full component sets and only the participants you message appear.

## Write your own workflow

Every workflow is a Markdown file with a title, a short description and one `plantuml` block:

```plantuml
hide unlinked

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

The order matters: palette and theme first, then your actors, then the component templates, then the messages.

**Component aliases** to use in your messages:

| Alias | Component | Alias | Component |
|---|---|---|---|
| `UI` | User Interface | `TDA` | Tool Deployment agent |
| `XAI` | AI Recommendation Engine | `RT` | Container Orchestration Runtime |
| `AA` | Authentication & Authorisation | `TOOL` | a deployed SONIC tool |
| `REG` | Tool Registry | `TP` | Telemetry Parser |
| `TDS` | Tool Deployment service | `SIEM`, `SOAR` | SOC platforms |
| `MI` | Monitored Infrastructure | `EXT` | External hosted service |

**Actors** (D2.2 §4.1): `SONIC_ACTOR(alias, "name")` for Tool Provider, Marketplace Operator, SOC Manager, SOC Analyst/Operator and SOC Platform Administrator.

**Flow colours** on arrows: `-[#FLOW_F1]>` telemetry, `-[#FLOW_F2]>` enriched telemetry & events, `-[#FLOW_F3]>` alerts & incidents, `-[#FLOW_F4]>` external; plain arrows are the control plane. `SONIC_FLOW_LEGEND()` adds the key.

**Building blocks** in `theme.puml`, for your own component files: boxes `SONIC_MARKETPLACE_BOX`, `PORTAL_BOX`, `PLATFORM_BOX`, `BRIDGE_BOX`, `SOC_ENVIRONMENT_BOX`, `BACKBONE_BOX`, `SOC_PLATFORMS_BOX`, `INFRA_BOX`, `EXTERNAL_BOX` (each closed with `END_BOX()`); participants `PORTAL_SVC`, `PLATFORM_SVC`, `BRIDGE_SVC`, `BACKBONE_SVC`, `SONIC_TOOL`, `SOC_PLATFORM`, `INFRA_ELEMENT`, `EXTERNAL_SVC`.

## Export a diagram as PNG

To use a diagram in a deliverable or in slides, export it as PNG:

- Open the [PlantUML online server](https://www.plantuml.com/plantuml).
- Paste the content of the `plantuml` block of your workflow between the `@startuml` and `@enduml` lines and submit.
- Open the PNG view and save the image into the [output](./output) folder, named after the workflow.

## Notes

- The two figures of this README, `output/example.png` and `output/example_min.png`, are PNG exports of the example workflow without and with `hide unlinked`. Export them again when the palette or the theme changes.
- The includes point at the `main` branch of `github.com/sonic-eu/workflows-uml`. A diagram therefore uses the templates published there, not your local copies: a change to a template shows up in the preview once it is pushed.
- The SONIC logo is embedded as a 16-level PlantUML sprite so the diagrams carry no image URL and server links stay short. The original PNG is in `images/`.
- The font defaults to Segoe UI. Set `!$SONIC_FONT = "..."` before including the theme to change it. On a machine without Segoe UI (most Linux systems, plantuml.com) PlantUML falls back to a default font, so the text looks slightly different.
- Teoz (`!pragma teoz true`) is needed for the nested boxes and is set by the theme.
