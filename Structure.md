1. Identify the problem domain the DSL is targeting
2. Identify the fundamental primitives needed to fully express the problem domain
3. Compose higher-level objects and express them using the primitives identified in (2)

Problem domains should be extensible or composable ( which one? ), so that for example a 2D space could be extended into a GUI by adding different window states and stateful widgets.

Alternatively, the data description problem domain could be exteneded 