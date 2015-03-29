|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|Obj_Delete|[Object.Destroy](http://docs.unity3d.com/ScriptReference/Object.Destroy.html)||
|Obj_IsDeleted|x == null|Destroyed UnityEngine.Objects will return true when null-checked|
|Obj_SetVisible, Obj_IsVisible|renderer.enabled|Objects that can be drawn have a [Renderer](http://docs.unity3d.com/ScriptReference/Renderer.html) component. Enabling/disabling it toggles visibility.|
|Obj_SetRenderPriority, Obj_SetRenderPriorityI, Obj_GetRenderPriority, Obj_GetRenderPriorityI|[renderer.sortingLayerID](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerID.html), [renderer.sortingOrder](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerName.html), [renderer.sortingLayerName](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerName.html)|[Additional information on Sorting Layers](https://unity3d.com/learn/tutorials/modules/beginner/2d/sorting-layers), can also use Z coordinate of position for 3D objects|
|Obj_GetValue, Obj_GetValueD, Obj_SetValue, Obj_SetValueD, Obj_DeleteValue, Obj_IsValueExists|No direct equivalent|Use the provided variables or make your own in your own custom scripts instead|
|Obj_GetType|[Object.GetType](https://msdn.microsoft.com/en-us/library/system.object.gettype%28v=vs.110%29.aspx)||