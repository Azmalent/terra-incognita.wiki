**Peat** is a new soil that can be found underwater in swamps. It can be used as fuel or tilled with a hoe to create Peat Farmland.

Peat increases growth rate of crops by 25% (configurable). This affects both plants on normal peat or crops on peat farmland. Additionally, peat farmland has a 50% chance to avoid being trampled.

**For pack developers**: peat works by forcing a random tick on the plant with the configured chance whenever it receives one. However, if the plant is multiple blocks tall (i.e. sugarcane), the topmost block must be ticked instead. If you have such plants in the pack, you need to add them to `terraincongita:peat_multiblock_plants` tag for them to work properly.