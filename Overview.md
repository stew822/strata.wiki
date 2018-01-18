The specification would consist of two main elements.
* `interfaces`, which act like interfaces in programming languages. 
* `descriptions`, which provide the configuration values for the object. These descriptions can fulfil interfaces.

Additionally, it may be useful to add a third type, which I am calling `maps`. These maps could map a single description to many interfaces. This could be useful, for example, if you have a database containing `pages`. The pages have a `title` and `content`. Without a map, you would have to describe the structure of a `page` in two places - the description for the database, and the description for the GUI interface used for editing pages. If you combined these two descriptions into a single description, the `map` structure would allow you to specify how the single description maps to both the database interface and the GUI interface.

