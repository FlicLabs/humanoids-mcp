---
name: humanoids
description: >-
  Zero-auth Streamable HTTP MCP server for HUMANOIDS.ORG (humanoids-org-mcp v3.1.0, 38 live tools): query 1,640 global robotics companies across 86 countries, 66 humanoid dossiers, 1,619 datasheet-verified hardware SKUs, 260 open-source repos, 353 public robotics equities, joint/battery/bus sizing calculators, BOM auditing, fleet ROI/TCO, geopolitics, and 2026-2045 trajectory models.
license: MIT
compatibility: Streamable HTTP MCP client (https://humanoids.org/api/mcp)
metadata:
  author: FlicLabs / HUMANOIDS.ORG
  version: "3.1.0"
  homepage: https://humanoids.org
  repository: https://github.com/FlicLabs/humanoids-mcp
---

# HUMANOIDS.ORG MCP Server (`humanoids-org-mcp` v3.1.0)

Use this skill whenever the user needs capabilities provided by **HUMANOIDS.ORG** via its live Streamable HTTP Model Context Protocol (MCP) server.

## 1. Connect the Remote MCP Server

- **Streamable HTTP Endpoint:** `https://humanoids.org/api/mcp`
- **Website / Docs:** https://humanoids.org
- **Official MCP Registry ID:** `io.github.FlicLabs/humanoids`

Authentication: **Zero-auth** (no API key or account required).

```bash
claude mcp add --transport http humanoids https://humanoids.org/api/mcp
```

Search robotics companies and parts for free. A one-time $49 payment buys a ZIP of CSV and JSON tables linked by shared IDs. [Free sample ZIP](https://humanoids.org/dataset/sample)

## 2. Live MCP Tools (38 Verified Tools)

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `get_pricing` | *(none)* | Compare the [free archive](https://humanoids.org/api/v1/data-package/archive) and [paid export](https://humanoids.org/dataset). |
| `prepare_checkout` | `confirmed`* | Once you give permission, your assistant sets `confirmed` to `true`. Open the link it returns to review your order. You’re charged only when you confirm payment on Stripe. Download in the browser you used to pay. |
| `get_public_data_package` | *(none)* | Get the version, collection counts, SHA-256 digest, and download URLs for the complete public robotics data package. |
| `search_robot_comparisons` | `q`, `focus` | Find sourced head-to-head robot comparisons by model name, manufacturer, or engineering focus. |
| `size_joint_actuator` | `lengthM`*, `linkMassKg`*, `payloadKg`*, `accelerationRadS2`*, `angleFromDownDeg`*, `outputSpeedRpm`*, +7 more | Size a rotary robot joint and compare the output demand with published actuator and reducer ratings. |
| `size_battery_pack` | `cellId`*, `series`*, `parallel`*, `averageWatts`*, `usableEnergyPct`*, `packHardwareKg`, +1 more | Compare series and parallel configurations for 48 V, 72 V and 96 V class robots using published cell data. |
| `estimate_robotics_wire_and_bus` | `awg`*, `loopLengthM`*, `conductorTempC`*, `loadA`*, `supplyV`*, `jointCount`*, +6 more | Calculate a DC wire loop and compare CAN FD and EtherCAT line occupancy at the same robot control rate. |
| `calculate_backlash_error` | `transmission`*, `backlashArcmin`, `leverMm`, `clearanceMm`, `leadMmPerRev` | Convert documented angular play or roller-screw axial clearance into geometric reversal error. |
| `audit_robotics_bom` | `csv`* | Match exact catalog IDs or manufacturer part numbers and identify records that merit a procurement review. |
| `calculate_robotics_fleet_tco` | `purchaseModel`*, `robots`*, `months`*, `purchasePerRobotUsd`, `annualMaintenancePerRobotUsd`, `monthlyRentalPerRobotUsd`, +8 more | Compare purchased or rented robots against your own labor baseline and calculate grid energy and magnet mass. |
| `get_robotics_catalog_part` | `id`*, `manufacturer` | Get a verified hardware SKU by an exact catalog ID or manufacturer part number. |
| `find_robotics_catalog_alternatives` | `id`*, `manufacturer` | Return verified allied-tagged components with the same catalog category and subcategory. |
| `list_robotics_battery_cells` | `id`, `manufacturer` | Read published quantitative cell profiles and their test conditions for the battery architect. |
| `list_robotics_transmission_ratings` | `id`, `manufacturer` | List exact actuator and transmission model ratings with variants, measurement bases and manufacturer sources. |
| `search_robotics_companies` | `q`, `sector`, `region`, `country`, `publicOnly`, `limit` | Search and filter HUMANOIDS.ORG's verified global robotics industry directory (1640 companies across 11 sectors and 86 countries). |
| `get_company_profile` | `idOrName`* | Retrieve a complete verified profile for a robotics company by slug id or name, including primary references, linked robots, documented hardware and software, and sector peers. |
| `list_humanoid_robots` | `q`, `collection`, `id`, `category`, `region`, `stage`, +1 more | Search 66 humanoid dossiers, 87 robotics platforms, or 36 dexterous hands with published specifications and source links. |
| `compare_humanoids` | `pair`, `ids` | Compare 2 to 4 flagship humanoid robots side-by-side across kinematics, mass, payload, DoF, compute, VLA stack, and disclosed unit price. |
| `find_supply_chain_components` | `q`, `layer`, `ndaaAlignedOnly` | Search Tier-1 humanoid and robotics hardware supply-chain components and suppliers (reducers, roller screws, motors, silicon, 3D LiDAR, tactile, batteries) with optional… |
| `calculate_fleet_roi` | `pricingModel`, `unitCostUsd`, `integrationUsd`, `raasMonthlyUsd`, `fleetSize`, `humanHourlyUsd`, +5 more | Compute transparent, zero-black-box humanoid/robot fleet payback months, annual labor offset, 3-year net return, and effective cost per operating hour. |
| `search_benchmarks` | `id`, `q`, `domain`, `simulator`, `includePhysicalCompetitions` | Search HUMANOIDS.ORG's 32 open standardized robotics/VLA evaluation benchmarks (HumanoidBench, MuJoCo Playground, Isaac Lab, BEHAVIOR-1K, LIBERO, SIMPLER, RoboCasa, RoboTwin 2.0… |
| `check_policy_standards` | `id`, `q`, `jurisdiction`, `environment`, `status`, `includeGlobalIso` | Look up applicable global robotics safety, AI, RF, and export-control regulations (27 primary frameworks: ISO 25785-1, ISO 10218:2025, EU Machinery Reg 2023/1230, EU AI Act… |
| `list_public_robotics_equities` | `q`, `exchangeRegion`, `basket`, `ndaaOnly`, `limit` | Query HUMANOIDS.ORG's 353 publicly traded robotics & supply-chain stock tickers across 25+ global exchanges and 6 Physical AI thematic baskets, with optional US/Allied NDAA… |
| `list_robotics_events` | `id`, `q`, `category`, `region` | List verified 2026–2027 global robotics conferences, trade expos, competitions, and binding regulatory deadlines (51 milestones including Future of Humanoids Summit D.C… |
| `get_robotics_analytics` | `section` | Return live real-data analytics & macro robotics benchmarks: humanoid spec medians/leaders, actuator paradigm splits, 1995–2026 global founding velocity across 813 companies, top… |
| `search_deployments` | `id`, `q`, `vertical`, `maturity`, `robotClass` | Search 130 source-verified real-world factory pilots, commercial RaaS contracts, and multi-site scaled robotics deployments (Figure × BMW, Agility × GXO, Apptronik × Mercedes… |
| `search_robotics_careers` | `collection`, `id`, `track`, `region`, `q` | Explore 6 humanoid & robotics engineering skill tracks, official U.S. BLS OEWS robotics wage benchmarks, open-source skill repos, and 32 official company careers portals. Use… |
| `model_humanoid_physics_and_materials` | `fleetMillions`, `avgPowerWatts`, `hoursPerDay`, `operatingDaysPerYear`, `magnetKgPerRobot`, `batteryKwhPerRobot`, +2 more | First-principles physics & raw-materials calculator for scaling humanoid fleets (10M to 3B robots) grounded in official IEA 2025 grid electricity, sintered NdFeB permanent magnet… |
| `model_labor_wage_crossover` | `unitCapexUsd`, `lifespanYears`, `shiftsPerDay`, `productivityRatio`, `robotsPerSupervisor`, `employerBurdenMultiplier` | Interactive physical-labor economics calculator comparing humanoid effective cost per human-equivalent hour against 9 official U.S. BLS OEWS May 2024 physical occupations (14.3M… |
| `model_embodied_ai_compute_and_data` | `targetRealTeleopHours`, `teleopOperatorHourlyUsd`, `collectionStations`, `rigCapexPerStationUsd`, `simSyntheticMultiplier`, `onboardComputeWatts`, +1 more | Embodied AI data-factory & edge-compute simulator modeling humanoid teleop trajectory collection costs, synthetic sim-to-real multipliers, onboard AI silicon battery share… |
| `search_robotics_timeline` | `id`, `era`, `category`, `fromYear`, `toYear`, `q` | Search HUMANOIDS.ORG's 67-milestone verified chronological history of robotics & humanoids from 1961 (Unimate) through 2027 (EU Machinery Regulation & D.C. Summit '27). |
| `analyze_robotics_geopolitics` | `layer`, `riskTier`, `ndaaOnly` | Analyze global robotics geopolitics across all 1640 verified companies (NDAA-Allied vs. China across 11 sectors), 8 critical humanoid supply-chain chokepoints (IEA 94% sintered… |
| `search_robotics_parts` | `category`, `protocol`, `index`, `priceType`, `ndaaOnly`, `q`, +1 more | Search HUMANOIDS.ORG's 1619 datasheet-verified robotics & humanoid hardware SKUs (QDD/harmonic/roller-screw actuators, ODrive/Moteus/EtherCAT drives, 3D LiDAR, RealSense/ZED… |
| `search_open_source_library` | `category`, `type`, `hasBom`, `q`, `limit` | Search HUMANOIDS.ORG's 260 link-verified open-source robotics & humanoid GitHub/Hugging Face repositories (open bipeds, arms, hands, LeRobot/openpi/GR00T VLAs, MuJoCo/Isaac… |
| `search_hardware_sourcing` | `vendorType`, `moqProfile`, `ndaaOnly`, `q`, `playbook` | Search 140 verified global robotics hardware distributors, fabricators, OEM stores, and testing labs, plus 14 prototype-to-production procurement playbooks. |
| `search_engineering_articles` | `collection`, `id`, `slug`, `category`, `q` | Search or retrieve HUMANOIDS.ORG's 24 long-form, primary-source robotics engineering guides. Pass exact slug for sections, equations, comparison tables, primary citations, and… |
| `get_2045_humanoid_forecast` | `scenario`, `year` | Retrieve HUMANOIDS.ORG's 2026–2045 interactive humanoid trajectory scenario model (Baseline Consensus, Accelerated VLA, or Supply-Constrained) covering US/Allied vs. China… |
| `generate_hardware_blueprint` | `prompt`, `mode`, `ndaaOnly`, `seedPartId` | Synthesize a complete robotics or hardware architecture blueprint (datasheet-verified BOM from 1619 SKUs, logical wiring, dimensioned mechanical envelopes, matched open-source… |

## 3. Recommended Workflows

1. Compare flagship humanoid robots side by side on payload, DoF, mass, compute, and disclosed unit price.
2. Size a rotary humanoid joint actuator and audit a robotics BOM against HUMANOIDS.ORG's 1,619 verified SKUs.
3. Model humanoid fleet ROI and labor wage crossover using official U.S. BLS OEWS wage benchmarks.

## 4. Guardrails

- Call the live MCP tools directly rather than guessing or fabricating responses.
- Verify required parameters against the live tool schema before invoking state-changing tools.
- For full endpoint details and privacy/security terms, consult https://humanoids.org/llms.txt and https://github.com/FlicLabs/humanoids-mcp/blob/main/SECURITY.md.
