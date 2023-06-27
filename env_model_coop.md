# env_model_coop
- Author: kmkz (e-mail: al_basualdo@hotmail.com )
- Description: Similar to env_model of SOHL engine. Useful to display models, activate its animations, and to replace item_generic, monster_furniture, cyclers and "dead monsters" entities.

### Keys

``model``
- "Model name" Model that will be displayed. 

``m_iszSequence_On``
- "Sequence when on" Name of the sequence that will play when it is on.

``m_iszSequence_Off``
- "Sequence when off" Name of the sequence that will play when it is off.

``m_iAction_On`` 
-"Behaviour when on" Behaviour of the entity when on, the are 3 options:
	
0: "Freeze when sequence ends" The sequence will play once and then will stay quiet.
1: "Loop" The sequence will play until the end and then will repeat.
2: "Change state when sequence ends" The sequence will play once and then will the the oposite sequence 

``m_iAction_Off`` 
- "Behaviour when off" same as above for the off sequence.

-----
``flags``
- 1: "Initially off" By default the on sequence will be played. Now the off sequence will be activated.
- 2: "Drop to floor" By default this float in the air. Now this will drop to the floor. 
- 4: "Solid" The entity is not solid by default. With this flags set it will be solid. 
---------------------------------------
- Note: if the sequence name is !none then no sequence will be played and the entity will stay frozen.
