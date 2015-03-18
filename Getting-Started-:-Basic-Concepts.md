Notice: This tutorial/reference assumes you know how to use Unity and able to use C#/object oriented programming at least on a basic level. If you are new to Unity, it would be best to go through an overview of how to use Unity. There are plenty of useful tutorials online.

# Basic Constructs:
**Danmaku Game Controller:** This is the controller for the entire game, there can only be one at all times. There are also a variety of them to choose from for a variety of different danmaku game types. The superclass of all of these Danmaku Game Controllers can be inherited from, so you can make your own Danmaku Game Controller if you wish.

**Danmaku Field:** This is a field where all the gameplay occurs. Players inside the field cannot leave it, and a camera for rendering the field is permanently bound to it.