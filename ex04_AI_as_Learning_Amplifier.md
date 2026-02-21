# Exercise 4: AI as Learning Amplifier

## Phase 1: Build Foundation (you first)
## Topic: Wireless Routing Protocols
**Active reading summary**
> Wireless routing protocols determine how data travels between devices in a network without physical cables. wireless protocols include
* reactive:(AODV-(Ad-hoc On-demand Distance Vector)): Creates routes only when needed
* Proactively maintains routing continously(OLSR (Optimized Link State Routing))
* IOT censors: Hybrid approach combining proactive and reactive elements

**Self-Explanation (Document Closed)**
> From memory, AODV is like asking for directions only when you need to go somewhere, you shout out "who knows how to get to X?" and someone responds with the path. OLSR is more like constantly updating a map so everyone always knows the best routes. DSR is like leaving breadcrumbs so the return path is already known. ZRP tries to get the best of both by keeping local routes updated but searching further when needed.

**Simple Scenario Design**
> Scenario: Small office with 8 wireless devices (laptops, printers, smartphones) spread across two floors.

**My Justification**
> AODV is ideal for this small dynamic office because its on demand approach and minimizes overhead for occational traffic, handles devices coming and going efficiently, and requires no constant maintenance or dedicated administrator.

## Phase 2: Strategic AI Use
> You get the basic alternatives: some protocols save energy but are slower to find routes (AODV), others are faster but use more bandwidth (OLSR), some try to balance both (ZRP), and others have different downsides like bigger data packets (DSR)—the best one depends on your specific situation.

## Phase 3: Real Application
### Smart City Network Design

### Requirements:
* 1,000 IoT sensors (air quality, noise, parking)
* 50 traffic lights
* 10 emergency vehicles (ambulances, fire trucks)

**My Initial Design:**

| component        |protocol choice|  justification   
| -----------------| --------------|--------------------------------------------------------
|IoT Sensors       |     AODV      | Battery-powered, intermittent transmission, need minimal overhead.
|Traffic Lights    |     OLSR      | Always on, need constant connectivity, predictable topology.
|Emergency Vehicles|     DSR       | High mobility, need fast route setup, benefit from source routing for priority.

**The failure points I identified**
* Traffic light coordination
* Scale mismatch
* Sensor battery drain
* Interference

**Refinement After AI Feedback:**

*AI suggested:*
* Consider cluster based routing for sensors to reduce broadcasts
* Use ZRP for traffic lights (local proactive, global reactive)
* Add a gateway layer to translate between protocol domains.
