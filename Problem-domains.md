# 2D visuals (images, user interfaces, text, etc.)

- UI should be foldable : https://www.toptal.com/software/declarative-programming
  IE. it should be composed of smaller fragments, eg. rectangles, circles, points
  like how an SVG image is made
  and the GUI elements should be composed of these smaller fragments
  then the view of the GUI (the monitor with pixels) is a sub-rectangle of the drawing space, which is infinite

- presentation logic somehow has to fit in with the UI
  (eg is centering text and changing layout size presentatin logic? Yes it is.
  what about moving from one frame to the next? Are mouse clicks etc. part of this problem domain? Not sure.
  What about collision detection / overlaps? Yes I think so.)
  
- should be able to project the 2D surface onto a 3D image, eg. to
  create a UI on a sphere in a 3D game
  

- business logic should be separate from the UI

- main link: http://wiki.c2.com/?DeclarativeGui
- http://wiki.c2.com/?ImmediateModeGui

# 3D space 

# describing data structures 
- primitives would be arrays, numbers, strings, records

# business / domain / application logic
- needs to be easy to use and declarative

# computational logic
- the logic used to manipulate and process data structures
- needs to be speedy

# Problem domain: sound?

