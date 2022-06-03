## What does it mean?

_Materialized_ suppliers' settings are the result of crossing (intersection) all previous levels of suppliers from the top (sunpu) to the bottom (agent).

### What kind levels do we have?

There are four levels from the top to the bottom:
1. Sunpu - all suppliers with EnabledStatement equal to Enabled or TestOnly are defined at this stage;
2. Root agency - the enabled suppliers from the top level (Sunpu) are intersected and limited by the root agency settings at this stage;
3. Child agency - the result of the enabled suppliers from the previous stage (root agency) is intersected and limited to the included suppliers of the child agency. This stage is optional since not all agencies may have child structures;
4. Agent - agent's suppliers settings, as well as all previous stages, intersects with his own parent level's enabled suppliers. So agent receives a materialized list of suppliers whose offers will be available during the search.

> ❗ The levels order from the top to the bottom matters.

## How does an intersection works?

When the settings of the higher level and the level which is following it intersect, the settings of the lower level are superimposed on the settings of the higher one. For example, according to the results of materialized calculations, the root agency has 5 suppliers enabled (supplier 1, supplier 2 ... supplier 5), and the child agency has three suppliers enabled (true) and two disabled (false) from this list. Then the result of thier intersection will be materialized settings with three suppliers enabled. It is also worth noting that there are no way to a child level has a supplier which is not included in the materialized settings of the parent level.

### What kind of enablement states do suppliers have?

There are three states of suppliers in sunpu: Enabled, TestOnly, and Disabled. Let's start with the simplest - Disabled. If the supplier's status is Disabled in sunpu, this supplier will not be included in the materialized settings of agencies and agents at all levels. Therefore, this supplier will not be displayed in searches. Next, let's analyze the state - Enabled. In this state, supplier will be enabled by standard at all levels until one of the levels of calculating materialized settings wouldn't directly disables (false) this supplier. Even if there are no direct indications of enablement (true). So, for example, if a new supplier is indicated in the sunpu as an enabled, but there are no settings regarding to this supplier in the settings of agencies and agents (whether it is enabled (true) or disabled (false)) then, according to the standard, it will be included in all these levels' materialized suppliers settings. And the last suppliers' state is TestOnly. This state is necessary in order to enable testing of suppliers by specific agencies and agents. In this case, to enable a supplier for a specific level, you need to enable this test supplier at each level up and on itself. For example, you need to enable a test supplier for an agent from a child agency. Then you must first enable the supplier for the root agency, then for the child agency, and finally for the agent itself.