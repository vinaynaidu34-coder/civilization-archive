# Batch 015 — Logistics, Supply Chains and Industrial Organization
**Batch ID:** ICA-B015  
**Date:** 2026-12-26  
**Chapters:** 168–171  
**Provenance:** NEW_AUTHORED  
**Status:** Text master / technical working draft; not independently specialist-validated.

> This batch is newly authored. It is not recovered historical text. It extends the archive after Batch 014 (chapters 164–167). The historical Recovery Edition 1.2.1 remains a PROVISIONAL QC WORKING CANDIDATE.

## Scope and learning outcomes
This batch treats logistics as a coupled physical, informational, financial, institutional and ecological system. It covers network design; demand, inventory and production coordination; transport and trade corridors; and supply-chain governance, resilience and environmental performance. It does not duplicate the preceding batch's communications protocols or the computing infrastructure chapters. Digital traceability is discussed only as an enabling control within logistics.

By the end, a reader should be able to map a multi-tier supply chain, estimate basic inventory and flow quantities, compare network alternatives, identify bottlenecks and single points of failure, design proportionate continuity measures, and specify measurable service, cost, safety and environmental requirements.

## Chapter 168 — Logistics networks, facilities and flow design

### 168.1 System model
A logistics network is a directed, capacitated graph. Nodes may represent suppliers, factories, consolidation centres, warehouses, ports, terminals, distribution centres, retailers and customers. Arcs represent transport or transfer links. Each node and arc has capacity, cost, lead time, reliability, constraints and an owner/operator. A valid design must satisfy demand while respecting capacity, compatibility, regulatory and service constraints.

Separate strategic, tactical and operational decisions:
- Strategic: facility locations, network topology, make/buy boundaries, modal mix and long-lived capacity.
- Tactical: inventory positioning, carrier allocation, replenishment policy, seasonal capacity and supplier allocation.
- Operational: dispatch, slotting, loading, sequencing, exception handling and proof of delivery.

### 168.2 Core equations and assumptions
A simplified capacitated facility-location model can be expressed as:
\[
\min \sum_i f_i y_i + \sum_{i,j} c_{ij}x_{ij}
\]
subject to:
\[
\sum_i x_{ij} \ge d_j,\quad \sum_j x_{ij}\le K_i y_i,\quad x_{ij}\ge0,\quad y_i\in\{0,1\}.
\]
Here, y_i indicates whether facility i is opened, f_i is its fixed cost, x_ij is flow from facility i to demand point j, c_ij is unit flow cost, d_j is demand, and K_i is facility capacity. This deterministic model omits uncertainty, congestion, multi-commodity compatibility, emissions, labour constraints and disruption scenarios unless explicitly added.

For a route with distance D and average effective speed v, nominal travel time is t=D/v. This is a planning approximation, not a delivery promise: stops, border processes, weather, driver hours, port dwell, congestion and handling must be modeled separately.

Network utilization is rho = flow/capacity. As utilization approaches 1, variability and queueing can cause disproportionate delay. Capacity planning should therefore include variability and service-level buffers rather than optimize every asset to nominal full utilization.

### 168.3 Practical design procedure
1. Define products, service classes, origin/destination geography, demand units and time horizon.
2. Map tier-1 suppliers and progressively discover upstream critical dependencies.
3. Geocode facilities and corridors; record actual operating calendars and constraints.
4. Measure demand, lead-time distributions, capacity, cost-to-serve, damage and service failures.
5. Establish baseline flows and identify bottlenecks, concentration and unserved demand.
6. Model alternative facility, inventory and modal configurations.
7. Stress-test disruptions, demand surges, fuel/energy price changes and regulatory changes.
8. Compare total landed cost, service, working capital, emissions, safety and recoverability.
9. Pilot with reversible commitments; define thresholds for scale-up or rollback.

### 168.4 Dependencies and failure modes
Dependencies include reliable master data, product classification, packaging dimensions, facility capability, carrier contracts, customs rules, labour availability, utilities, road/rail/port access and information exchange. Common failures include incorrect location or product master data, capacity double-counting, hidden subcontracting, poor dock scheduling, incompatible handling equipment, unmodeled return flows, and optimizing one facility while increasing system-wide cost.

Safety controls include traffic segregation, pedestrian/forklift separation, safe dock edges, load restraint, ergonomics, fatigue management, hazardous-material segregation and documented emergency access. Site-specific risk assessments and applicable occupational, fire, transport and building requirements govern implementation.

### 168.5 Exercise
Design a two-warehouse network serving five demand zones. Compare one central warehouse against two regional warehouses. State demand, fixed facility costs, variable transport costs, capacities and service constraints. Solve or enumerate the simplified model, then identify at least three omitted real-world effects that could reverse the result.

## Chapter 169 — Demand planning, inventory, procurement and production coordination

### 169.1 Demand and replenishment
Demand planning combines observed consumption, known orders, seasonality, promotions, lifecycle effects and uncertainty. Forecasts are not facts. Track bias and error by product, horizon and demand regime; aggregate error can conceal severe stockout risk for critical items.

For independent, stationary demand with constant replenishment lead time, a simple reorder point is:
\[
ROP=\bar d L + SS
\]
where average demand per time unit is d-bar, lead time is L, and SS is safety stock. If demand during lead time is approximately normal with standard deviation sigma_LT, then SS=z sigma_LT for a chosen service factor z. This approximation is inappropriate without adjustment for intermittent demand, correlated demand, nonstationarity, censored sales, variable lead time or heavy-tailed disruption.

A classical economic order quantity is:
\[
Q^*=\sqrt{\frac{2DS}{H}}
\]
where D is annual demand, S is fixed order/setup cost and H is annual holding cost per unit. EOQ assumes stable demand, known costs, instantaneous replenishment, no quantity discounts and no capacity or perishability constraints. It is a benchmark, not a universal policy.

Inventory turns = annual cost of goods sold / average inventory value. Days inventory outstanding is approximately 365 / turns when the period and accounting definitions are consistent. Neither metric alone measures resilience or availability.

### 169.2 Segmentation and policy
Segment by criticality, demand variability, value, shelf life, substitutability, supply risk and recovery time. ABC classification by annual consumption value may help prioritize control effort, but must not be confused with criticality: a low-value seal, reagent or spare may halt an entire operation. Use service-level targets that reflect consequence of shortage, not just price.

Procurement should qualify suppliers for technical conformity, capacity, financial continuity, labour and environmental practices, cyber/data exposure where relevant, geographic concentration and sub-tier visibility. Dual sourcing only improves resilience when sources are genuinely independent and have validated capacity, tooling, logistics and qualification.

### 169.3 Production and material flow
A basic material balance is:
\[
I_{t+1}=I_t+R_t-D_t
\]
where I is inventory, R receipts and D issues/consumption over period t. Reconcile physical inventory with system records; distinguish available, allocated, quarantined, in-transit, consigned and work-in-process stock.

Production planning links demand to bills of material, routings, labour, equipment, utilities, maintenance windows and supplier constraints. A nominal schedule that ignores setup time, yield loss, maintenance, quality holds and shared bottlenecks is not executable.

### 169.4 Procedures, controls and failure modes
- Maintain controlled item masters, bills of material, approved vendor lists and revision-effective dates.
- Establish forecast ownership, versioning, forecast-error review and exception thresholds.
- Set replenishment parameters by segment; document overrides and expiry dates.
- Perform cycle counts and root-cause inventory adjustments.
- Validate supplier capacity and lead-time distributions, not just quoted lead times.
- Use incoming inspection and quarantine rules proportionate to consequence.
- Track obsolescence, shelf life, cold-chain excursions and hazardous-material compatibility.

Failure modes include bullwhip amplification, phantom inventory, forecast bias, long-tail shortages, supplier allocation, quality escapes, counterfeit/substituted components, obsolete stock, single-source dependence and unrecorded engineering changes. Controls include end-to-end demand visibility, smaller and more frequent information updates where practical, supplier collaboration, qualification, traceability, safety stock based on risk, and disciplined engineering change control.

### 169.5 Exercise
A component has mean daily demand 40 units, standard deviation 12 units, replenishment lead time 8 days, and a target cycle-service factor z=1.645. Assuming independent normal daily demand and fixed lead time, estimate safety stock and reorder point. Then explain why this calculation may understate risk if lead time is also variable or demand spikes during regional disruptions.

## Chapter 170 — Freight transport, trade corridors and border operations

### 170.1 Modal system
Road, rail, inland waterway, maritime, air, pipeline and intermodal transport have different speed, capacity, energy, cost, flexibility, safety and geographic characteristics. Modal selection should compare door-to-door performance, not line-haul speed alone. Include first/last mile, transshipment, terminal dwell, customs, inspection, temperature control, packaging, damage, insurance and schedule reliability.

A generalized logistics cost can be written:
\[
C_{total}=C_{linehaul}+C_{handling}+C_{inventory}+C_{border}+C_{damage}+C_{risk}+C_{externalities}.
\]
The components must be defined consistently to avoid double counting. Inventory-in-transit cost depends on cargo value, financing/holding rate and time; externalities may include greenhouse-gas emissions, air pollution, noise, congestion and land use.

For a shipment with mass m tonnes and distance d kilometres, tonne-kilometres are m d. An emissions estimate is:
\[
E=\sum_k A_k EF_k
\]
where A_k is activity (e.g., tonne-km, vehicle-km, fuel or energy) and EF_k is the matching emission factor. Boundaries, load factors, empty running, fuel pathway, refrigerant leakage and allocation rules must be explicit. Avoid comparing factors with different system boundaries.

### 170.2 Corridor operations
A corridor is a linked system of roads/railways/waterways, ports and inland terminals, border agencies, utilities, digital systems, service providers and communities. Corridor performance depends on the weakest constrained segment and coordination across jurisdictions.

Map critical nodes and chokepoints; estimate normal and disrupted throughput; identify alternate routes, transshipment points, repair resources, customs arrangements and emergency permissions. A detour is not a viable alternative unless capacity, equipment compatibility, permits, insurance, security, crew availability and onward handling are verified.

### 170.3 Border, documentation and trade facilitation
Shipment data must reconcile commercial invoice, packing list, transport document, origin evidence, classification, permits, licences, safety data, security filings and customs declarations as applicable. Requirements differ by jurisdiction, commodity, destination and current sanctions/export-control rules. Use current official customs and regulator guidance; do not rely on a generic checklist as legal advice.

Traceability requires persistent identifiers, event timestamps, custody transitions, data provenance, correction history and access controls. Digital documents do not remove the need for legally valid signatures, record retention, inspection or original documents where mandated.

### 170.4 Safety, security and failure modes
Key hazards include vehicle collisions, fatigue, cargo shift, dangerous goods incidents, fire, theft, piracy, extreme weather, temperature excursions, port congestion, cyber compromise, sanctions violations and border closure. Controls include competent operators, load securement, dangerous-goods classification and training, route risk assessment, emergency response, secure seals, verified counterparties, cargo insurance and auditable records. Never improvise handling or emergency response for dangerous goods; follow the applicable competent authority and trained response procedures.

### 170.5 Exercise
Compare road-only and rail-plus-road movement for 500 tonnes over 900 km. Build a door-to-door cost and time model including terminals, inventory in transit, first/last mile and schedule reliability. State the emission-factor source and boundary. Run a scenario where a key terminal is unavailable for 72 hours and quantify the consequences.

## Chapter 171 — Supply-chain governance, resilience, sustainability and industrial organization

### 171.1 Governance and operating model
Supply chains cross organizational and national boundaries. Governance must assign decision rights, data ownership, service obligations, quality responsibilities, audit rights, incident notification, continuity duties, liability, change control and dispute resolution. Map the legal entity, actual operator, subcontractors and beneficial dependencies rather than assuming the contracting supplier controls every tier.

Industrial organization includes vertical integration, outsourcing, contract manufacturing, platform coordination, cooperatives, public procurement, strategic stockpiles and public-private infrastructure. No single model is universally superior. Evaluate transaction costs, capability, bargaining power, learning, competition, resilience, accountability and the public interest.

### 171.2 Risk and resilience
Maintain a risk register with hazard, exposure, vulnerability, consequence, detection, time-to-impact, time-to-recover, owner, mitigation and residual risk. Distinguish routine disruptions from low-frequency systemic events. A supplier's financial rating or country score is not a substitute for dependency mapping and scenario analysis.

Useful metrics include:
- OTIF (on-time in-full), with explicit definition of promise date and tolerance.
- Fill rate and stockout frequency.
- Lead-time mean, dispersion and tail percentiles.
- Time to detect, respond, recover and restore full throughput.
- Supplier and geography concentration.
- Percentage of critical inputs with qualified alternatives.
- Waste, damage, energy use and emissions per functional unit.
- Worker injury, near-miss and labour-practice indicators.

A simplified availability approximation for a repairable asset is MTBF/(MTBF+MTTR), assuming stable alternating up/down behavior and meaningful definitions of failure and repair. It is not a complete measure of network resilience: common-cause failures, dependencies, degraded modes and correlated outages require system-level modeling.

### 171.3 Climate, environment and responsible sourcing
Evaluate emissions, water, land, biodiversity, packaging, waste, pollution, labour conditions and community impacts across relevant lifecycle stages. Prioritize material hotspots and credible supplier data. Avoid shifting impacts from one geography or tier to another. Environmental claims require transparent boundaries, factors, allocation and evidence; offsets do not replace direct reduction and due diligence.

### 171.4 Continuity planning procedure
1. Identify critical products, services and populations dependent on them.
2. Map multi-tier suppliers, transport corridors, utilities, data and workforce dependencies.
3. Define tolerable outage, minimum service, recovery objectives and maximum backlog.
4. Model plausible scenarios and compound disruptions.
5. Select proportionate options: alternate suppliers, inventory, capacity reservation, redesign, substitution, repair capability, route alternatives and mutual aid.
6. Validate alternatives with physical trials, contracts, permits and quality qualification.
7. Establish triggers, authority, communication channels and resource allocation.
8. Exercise plans, record deficiencies, assign owners and retest corrective actions.

### 171.5 Failure modes and safeguards
Resilience initiatives can fail through false diversification, correlated suppliers, untested alternate routes, stale continuity plans, excessive inventory obsolescence, opaque subcontracting, cyber dependency, inadequate working capital, poor labour conditions and incentives that reward local efficiency while externalizing system risk. Safeguards include independent verification, multi-tier mapping, stress tests, supplier engagement, transparent metrics, governance reviews and documented residual-risk acceptance.

### 171.6 Applied exercise
Select an essential product (e.g., a generic water-treatment consumable, grid component or medical supply). Map at least three tiers, one transport corridor and two enabling utilities. Identify a compound disruption. Propose three resilience interventions and compare cost, lead time, environmental impact, implementation dependency and residual risk. Define measurable recovery criteria.

## Batch acceptance checklist
- [ ] Validate all equations, units and assumptions.
- [ ] Confirm current legal and regulatory requirements for the specific commodity and jurisdictions.
- [ ] Map each consequential technical, safety and regulatory claim to an authoritative source.
- [ ] Review dangerous-goods, worker-safety, food/pharmaceutical cold-chain and transport controls with competent specialists where applicable.
- [ ] Check for duplicate coverage against prior chapters and document any intentional cross-reference.
- [ ] Perform editorial, completeness, accessibility and source-link checks.
- [ ] Generate standalone PDF, reopen it, inspect rendered pages, extract text, count pages and verify SHA-256.
- [ ] Integrate into a new cumulative edition without altering earlier releases.

## Limitations
This is a general educational framework, not legal, customs, engineering, occupational-safety or investment advice. Numerical models are simplified and require local data, explicit system boundaries and validation before operational use. Standards and regulations change; verify the currently applicable edition and jurisdiction. No independent specialist review is claimed.
