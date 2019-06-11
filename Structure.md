1. Identify the problem domain the DSL is targeting
2. Identify the fundamental primitives needed to fully express the problem domain
3. Compose higher-level objects and express them using the primitives identified in (2)

Problem domains should be extensible or composable ( which one? ), so that for example a 2D space could be extended into a GUI by adding different window states and stateful widgets.

Problem domains need to talk to each other, ie. a GUI needs to be able to send commands to a procedural domain to do work. Each problem domain should probably have it's own interface or be connected by a separate "messaging" problem domain, which can send messages from one problem domain to another. 