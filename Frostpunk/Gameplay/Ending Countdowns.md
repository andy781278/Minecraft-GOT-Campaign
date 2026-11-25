---
civil_war: 0
exodus: 0
fuel: 0
---
## Rules
- There are three countdowns: Fuel, Civil War, and Exodus.
- Each countdown starts at 0 and counts up. The ending for that countdown triggers at 12.
- The first countdown to reach 12 decides how the city collapses. The final chapter is played during that collapse.
- A countdown cannot go below 0.
- If two countdowns reach 12 at the same time, both endings happen together.

> [!info] We can adjust the ending trigger amount if we need more time


### How Countdowns Move

| Source               | Amount          |
| -------------------- | --------------- |
| Time passing         | +1 to all three |
| Minor job            | +1 or −1        |
| Major job            | +2 or −2        |
| Campaign-scale event | +3 or −3        |

### Stages

Each countdown has three stages before its ending. A stage triggers when the countdown reaches its value and stays in effect for the rest of the campaign, even if the countdown later drops.

| Value | Stage |
|---|---|
| 3 | Stage 1 |
| 6 | Stage 2 |
| 9 | Stage 3 |
| 12 | Ending |

### Visibility
- Players always know that all three countdowns exist.
- Players do not see the true values by default. They learn a value through:
  - A faction at a high enough Relationship sharing it.
  - A successful check, such as reading records or questioning the right person. Medium gets +/- 2, Hard gets +/- 1, Super Hard gets accurate.
- Each countdown has a faction that knows its true value. This is listed under each countdown.
- Stages are visible in the city when they trigger, whether or not the players know the number.


## Fuel
```meta-bind
INPUT[progressBar(minValue(0), maxValue(12), stepSize(1)):fuel]
```
The city's coal reserve running out.

**Known by:** Fuel office, Records clerks, Annesheim shipment handlers.
**Public value:** The Fuel office reports the reserve as sufficient for eleven years. This figure is false.
### Advances (+)
- Stealing or selling city coal.
- Raiding or sabotaging Annesheim shipments.
- Failed heating hubs.
- Damaged heat lines.
### Slows (−)
- Protecting Annesheim shipments.
- Recovering fuel caches from the Frostland.
- Restoring a hub with a Petra Core.
- Smuggling people out of the city.
### Stages
- **Stage 1:** Outer districts drop from 4 hours of hub output per day to 3. Coal prices in heatstamps rise.
- **Stage 2:** One district loses heat entirely. Its residents move into other districts. The Stewardry seizes private fuel.
- **Stage 3:** Inner districts are rationed. The Stewardry posts weekly death counts.
- **Ending:** The reserve runs out. The hubs shut down one at a time over one winter.


## Civil War
```meta-bind
INPUT[progressBar(minValue(0), maxValue(12), stepSize(1)):civil_war]
```

Open fighting between the Second Snowfinches and the Second Provisionals.

**Known by:** Second Snowfinches, Second Provisionals.
### Advances (+)
- Jobs for the Second Snowfinches, such as moving pamphlets, weapons, or people.
- Attacks on Second Provisional officers or depots.
- Public executions.
- Relations between the Sunken and the Second Provisionals breaking down.
- Exposing the fuel lie.
### Slows (−)
- Brokering deals between factions.
- Informing on Snowfinch cells.
- Keeping the Sunken and the Second Provisionals at peace.
### Stages
- **Stage 1:** Curfews are imposed. Arrests increase.
- **Stage 2:** The Snowfinches attack Second Provisional depots. Checkpoints go up between districts. Control of the Sunken tunnels is contested.
- **Stage 3:** Open fighting starts in the outer districts. Conscription expands.
- **Ending:** Open war. The Second Provisionals bomb districts. Hubs are damaged in the fighting.


## Exodus
```meta-bind
INPUT[progressBar(minValue(0), maxValue(12), stepSize(1)):exodus]
```
Too many people leaving for the city to keep running.

**Known by:** The Pilgrims, the Sunken. The Stewardry stops publishing departure numbers.

### Advances (+)
- Smuggling people out of the city.
- Jobs for the Pilgrims.
- Food allocation cuts.
- Executions of Technomancers.
- Exposing the fuel lie.
### Slows (−)
- Exposing Pilgrim smuggling routes.
- Catching other smugglers.
- Securing food supplies.
- Jobs that improve conditions in the outer districts.
### Stages
- **Stage 1:** More guards are posted on the walls. Smuggling prices rise.
- **Stage 2:** Buildings in the outer districts are empty. Labor quotas go unmet. Conscripts are sent to the mines.
- **Stage 3:** A hub shuts down because it has no operators. Wall guards desert.
- **Ending:** Too few people remain to run the hubs and mines. The city cannot keep itself running.
## Actions That Move More Than One Countdown

| Action                        | Fuel | Civil War | Exodus |
| ----------------------------- | ---- | --------- | ------ |
| Smuggling people out          | −1   |           | +1     |
| Exposing the fuel lie         |      | +2        | +2     |
| Informing on the Snowfinches  |      | −1        | +1     |
| Restoring a hub               | −2   |           | −1     |
| Raiding an Annesheim shipment | +1   | +1        |        |
