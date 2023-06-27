- Author: kmkz (e-mail: al_basualdo@hotmail.com )
- Description: This renders gradually an entity from an amount to another. Starting from a initial value of the target entity(renderamt) to 
a final value (this entity renderamt). Inspired on env_render from SOHL.

### Keys

#### Target entity

``renderamt``:
- "FX amount" Initial render amount. 

#### This entity

``renderamt`` 
- "Render final value" Final render amount. 

``speed`` 
- "Rendering time" Time that will take to start rendering the entity until finish. With higher values will do the rendering more slow.

``health``
- "change solid render value" Value on render amount that will trigger the change in the solid state of the entity.
If the render amount is dropping will change from solid to non solid.
If the render amount is raising will change from non solid to solid.

``rendermode``
- "Render mode" Sets the rendermode of the target entity.
---------------------------------------

``spawnflags``
- 1: "Destroy target after use"
Destroys the entity after use.
- 2: "Change solid value"
Enables the usage of health|"change solid render value" check these for more information. 
- 4: "Render solid when finished"
Entities will change its rendercolor while rendering. This changes the rendercolor to solid
when finished.