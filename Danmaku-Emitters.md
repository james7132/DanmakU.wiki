Danmaku Emitters is one of the most basic units of DanmakuUnity2D with a simple function: to fire Danmaku. It contains information of how to fire Danmaku in a given pattern. However, by itself it does nothing. It has a few required and optional components:

Required:
* Danmaku Prefab - **What** Danmaku should it fire.
* Danmaku Trigger(s) - **When** should it fire.
* Danmaku Source(s) - **Where** should it fire.

Optional:
* Fire Modifiers -  In what kind of Pattern should it fire.
* Danmaku Control Behaviors - How should the bullets fired behave.

`DanmakuEmitter` is a sealed class, and cannot be inherited from or customized.