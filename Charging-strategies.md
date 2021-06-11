# Charging strategies explained

The core of SpiceEV are the different charging strategies. They decide how to react to events, when to charge the cars and by how much. To see how to set strategy options, see ...some other page...


### Greedy
Your most basic and dumb strategy. Charges one vehicle after the next with full power until the desired state of charge (SoC) is reached. Depending on the grid connector (GC), multiple cars may be charged in one timestep.

May charge above the desired SoC if there is surplus feed-in power or the energy price is cheap.

Stationary batteries supported: :heavy_check_mark: 

Strategy option|default|explanation
---------------|-------|-----------
CONCURRENCY|1.0|Reduce maximum available power at each charging station. A value of 0.5 means only half the power is available.
PRICE_THRESHOLD|0.001|A price below this is considered cheap. Unit: € / 1 kWh

### Balanced
Each car is charged such that it uses its complete standing time to reach the desired SoC. May charge more power (and above the desired SoC) if there is surplus feed-in power or the energy price is cheap.

Implementation notice: uses a binary search to find the minimum viable charging power.

Stationary batteries supported: :heavy_check_mark: 

Strategy option|default|explanation
---------------|-------|-----------
EPS|10^-5|Difference at which two floats are considered equal
ITERATIONS|12|Minimum depth of binary search to find charging power
PRICE_THRESHOLD|0.001|A price below this is considered cheap. Unit: € / 1 kWh

### GreedyMarket
Moves charging events to times with lowest energy prices. Only one grid connector supported.

Stationary batteries supported: :heavy_check_mark: 

Strategy option|default|explanation
---------------|-------|-----------
CONCURRENCY|1.0|Reduce maximum available power at each charging station. A value of 0.5 means only half the power is available.
EPS|10^-5|Difference at which two floats are considered equal
HORIZON|24|number of hours to look ahead
PRICE_THRESHOLD|0.001|A price below this is considered cheap. Unit: € / 1 kWh

### Inverse
Charging strategy that prioritizes times with lower power costs. The idea is to find the minimum viable cost threshold (per car or for the whole fleet). This way, timesteps with less external load and smaller costs are prioritized for loading. In times with low cost, the maximum available power is used, no computation needed.

The computed cost is used to find the corresponding power for each future timestep, which is then distributed to the vehicles. This distribution is done using sub-strategies:

- greedy: vehicles charge as much as possible, one after the other (vehicles below desired SoC charge first)
- needy: power is allocated according to missing power needed to reach the desired SoC
- balanced: power is distributed evenly among vehicles below desired SoC. Surplus is then distributed evenly among all cars
- individual: cost is not computed for whole fleet, but for each vehicle individually

Stationary batteries supported: :heavy_check_mark:

Strategy option|default|explanation
---------------|-------|-----------
EPS|10^-5|Difference at which two floats are considered equal
HORIZON|24|number of hours to look ahead
ITERATIONS|16|Minimum depth of binary search to find cost
LOAD_STRAT|"greedy"|charging strategy, see above
PRICE_THRESHOLD|0.001|A price below this is considered cheap. Unit: € / 1 kWh

### V2G
Vehicle-to-grid/vehicle-to-home. Similar to Inverse, but can feed energy back for local use. No __inidvidual__ charging sub-strategy. Only considers time until all cars have left, at most 24 hours. Only one grid connector supported.

Stationary batteries supported: :negative_squared_cross_mark: 

Strategy option|default|explanation
---------------|-------|-----------
EPS|10^-2|Difference at which two floats are considered equal
LOAD_STRAT|"greedy"|charging strategy. Supported: greedy, needy, balanced
SAFE_DISCHARGE|0|adjsut how much energy above desired_soc can be given back
USE_COST|False|keep cost constant over time, otherwise keep power constant 

### Schedule
Allocate power according to grid operator schedule. Implements different sub-strategies:

- greedy: Cars charge as much as possible to reach the set schedule. Vehicles below desired SoC get charged first, then in order of departure.
- needy: Cars charge in proportion to the energy required to reach their desired SoC. All cars charge at the same time to reach the desired schedule. Cars not in need of much power are handled first, as they may fall below their minimum power limit and leave more power to the rest of the fleet.
- balanced: The scheduled power target is distributed evenly among the fleet. If this causes vehicles to fall below their minimum power limit, cars are excluded from charging in order of importance (fully charged, time of departure).

Stationary batteries supported: :negative_squared_cross_mark: 

Strategy option|default|explanation
---------------|-------|-----------
CONCURRENCY|1.0|Reduce maximum available power at each charging station. A value of 0.5 means only half the power is available.
EPS|10^-3|Difference at which two floats are considered equal
LOAD_STRAT|"needy"|charging strategy, see above