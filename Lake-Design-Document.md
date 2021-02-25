Lake is designed to be a system that simulates a world with agents that behave in it. The purpose is to model human minds. 

# High-Level Breakdown

* World (procgen generates worldrep)
   * AgentPrime (Lake)
      * imagined world (SOILIE generates imworlds)
          * imagined agents
   * Agent2
   * Agent3
   * Agentn

# Design philosophy

This project will be designed to be modular, such that more detailed models can be replaced with simpler or more complex versions over time, and at the discretion of the modeler. For example, there might be a high-level object placement in SOILIE, but this can be replaced with a computational neuroscience module that does the same thing. 

# World

The world representation, or worldrep, is a description of the world that the agents interact with. This might be made by hand and stored. Alternately, a given worldrep might be created by procedural generation (procgen). Procgen is not intended to model human imagination; it simply creates worlds in an efficient and effective way.

# Agents

Agents behave in the world, perceiving it and acting in it. 

## AgentPrime

AgentPrime is the agent that serves as the primary agent model of human cognition, Lake. It has subsystems for different parts of cognition. 

### Imagined World

AgentPrime can use its imagination (SOILIE) to create imagined scenarios, or imaginings (imworlds). SOILIE is a kind of procedural generation, but unlike the procgen that creates the worldrep, SOILIE is intended to work like human imagination does. An imworld might have imagined agents in it, which are different from the other agents directly in the worldrep.