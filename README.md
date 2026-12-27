# Huailang (Luke) Peng

I'm an undergraduate at New York University studying operations research. I work on inventory and allocation decisions under uncertain demand and supply.

## How much does a more conservative demand model cost?

In a 100-period inventory example, allowing demand distributions to respond to past demand raises the optimal order from 57.405 to 58.747 units. **The change in order accounts for 55.07% of the increase in worst-case cost.** The rest comes from evaluating the same order under the more conservative model.

[Read the research brief on distributionally robust inventory optimization →](https://github.com/Luke-HLP2007/inventory-rectangularization#readme)

### In progress · Learning when to reserve shared components

In an assemble-to-order system, should a scarce part go to today's customer or be held for tomorrow? Across 10,752 paired scenarios, I varied how often shipments arrive together while keeping each group's arrival probability fixed. The optimal decision changed in **446 pairs (4.15%)**. I'm studying when learning these dependencies helps a planner decide which orders to fill.
