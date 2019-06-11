We need declarative, resolution-independent 2D graphics, with utility to interact with the mouse in way that the transform functions can cope with. We also need to consider time as a dimension, if we want to include animations as part of the problem domain and length of mouse clicks (as well as fade-in, fade-out, etc). Transparency is also required.



- See this paper https://link.springer.com/chapter/10.1007/978-3-642-45284-0_1 Klint, P. and Van Der Ploeg, A., 2013, January. A library for declarative resolution-independent 2d graphics. In International Symposium on Practical Aspects of Declarative Languages (pp. 1-18). Springer, Berlin, Heidelberg.
- See this bachelor thesis based on that paper https://www.informatik.uni-kiel.de/~mh/lehre/abschlussarbeiten/bsc/Teegen.pdf


However, the complete specification of this domain would be too challenging and time consuming to prepare a sample application. The following primitives would probably be all that would be needed to construct a GUI and a toy application:
- Paths
- Transformations
- Text
- Rectangles (rounded, filled, and non-filled)
- Circles

## Graphical User Interface
An extension of this problem domain would be a graphical user interface, which would need to add
- stateful widgets
- user interaction with the mouse and keyboard
- "screens" (different collections of widgets that are shown at different times)

Audio output would only need to be considered where videos are used, as by definiton audio isn't really required for a graphical user interface.