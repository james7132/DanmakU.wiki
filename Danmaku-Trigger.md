Danmaku Triggers are one of the most basic units of Danmaku Unity 2D. Depending on the implementation, Danmaku Triggers tell the system that an event has occurred or should occur.

Danmaku Triggers use a publish and subscribe model. Danmaku Triggers do not know about any of the events tied to its trigger. Instead the events subscribe as a listener to the Danmaku Trigger. When the trigger goes off, all of the events tied to the Danmaku Trigger are tripped.

Below are some of the implemented Danmaku Triggers implemented in Danmaku Unity 2D.

###Timed Trigger
This is a simple Danmaku Trigger that sends a trigger message at a fixed time interval.

###Collider Trigger
A trigger that sends a trigger message each time it collides with a Unity Engine collider. It can filter which tags trip the trigger.

###Danmaku Collider Trigger
A trigger that sends a trigger message each time it collides with a Danmaku Unity 2D Danmaku. It can filter which tags trip the trigger.

##Custom Triggers
Custom Triggers can be implemented by subclassing the `DanmakuTrigger` class. 