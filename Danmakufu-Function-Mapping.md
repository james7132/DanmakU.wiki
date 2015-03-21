###Math Functions
|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|add|[+](https://msdn.microsoft.com/en-us/library/k1a63xkz.aspx)|Standard C# operator *|
|subtract|[-](https://msdn.microsoft.com/en-us/library/wch5w409.aspx)|Standard C# operator *|
|multiply|[*](https://msdn.microsoft.com/en-us/library/z19tbbca.aspx)|Standard C# operator *|
|divide|[/](https://msdn.microsoft.com/en-us/library/3b1ff23f.aspx)|Standard C# operator *|
|remainder|[%](https://msdn.microsoft.com/en-us/library/0w4e0fzs.aspx)|Standard C# operator|
|power|[Mathf.Pow](http://docs.unity3d.com/ScriptReference/Mathf.Pow.html)|
|min|[Mathf.Min](http://docs.unity3d.com/ScriptReference/Mathf.Min.html)|
|max|[Mathf.Max](http://docs.unity3d.com/ScriptReference/Mathf.Max.html)|
|log|[Mathf.Log](http://docs.unity3d.com/ScriptReference/Mathf.Log.html)|
|log10|[Mathf.Log10](http://docs.unity3d.com/ScriptReference/Mathf.Log10.html)|
|cos|[Mathf.Cos](http://docs.unity3d.com/ScriptReference/Mathf.Cos.html)|
|sin|[Mathf.Sin](http://docs.unity3d.com/ScriptReference/Mathf.Sin.html)|
|tan|[Math.Tan](http://docs.unity3d.com/ScriptReference/Mathf.Tan.html)|
|acos|[Mathf.Acos](http://docs.unity3d.com/ScriptReference/Mathf.Acos.html)|
|asin|[Mathf.Asin](http://docs.unity3d.com/ScriptReference/Mathf.Asin.html)|
|atan|[Mathf.Atan](http://docs.unity3d.com/ScriptReference/Mathf.Atan.html)|
|atan2|[Mathf.Atan2](http://docs.unity3d.com/ScriptReference/Mathf.Atan2.html)|
|rand|[Random.Range](http://docs.unity3d.com/ScriptReference/Random.Range.html)|
|round|[Mathf.Round](http://docs.unity3d.com/ScriptReference/Mathf.Round.html), [Mathf.RoundToInt](http://docs.unity3d.com/ScriptReference/Mathf.RoundToInt.html)|
|truncate|[Mathf.FloorToInt](http://docs.unity3d.com/ScriptReference/Mathf.FloorToInt.html)|
|ceil|[Mathf.Ceil](http://docs.unity3d.com/ScriptReference/Mathf.Ceil.html), [Mathf.CeilToInt](http://docs.unity3d.com/ScriptReference/Mathf.CeilToInt.html)|
|floor|[Mathf.Floor](http://docs.unity3d.com/ScriptReference/Mathf.Floor.html)|
|absolute|[Mathf.Abs](http://docs.unity3d.com/ScriptReference/Mathf.Abs.html)|
|modc|No Equivalent|

\* - can be used with Vectors as well (Vector addition, subtraction, scalar multiplication, and scalar division)

###Text Functions
|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|InstallFont|No Direct Equivalent|Fonts are imported as Assets instead.[See here](http://docs.unity3d.com/Manual/class-Font.html).|
|ToString|[Object.ToString](https://msdn.microsoft.com/en-us/library/system.object.tostring%28v=vs.110%29.aspx)|Standard C# object function, usually not needed, is automatically called when working with strings|
|IntToString|[Int.ToString](https://msdn.microsoft.com/en-us/library/6t7dwaa5%28v=vs.110%29.aspx)|Standard C# integer function, usually not needed, is automatically called when working with strings|
|itoa|No Equivalent|Generally not needed, use Int.ToString instead. **|
|rtoa|No Equivalent|Generally not needed, use Float.ToString instead. **|
|rtos|No Equivalent|Generally not needed, use Float.ToString instead. **|
|vtos|No Equivalent|Generally not needed, call ToString on the variable instead. **|
|atoi|[Integer.Parse](https://msdn.microsoft.com/en-us/library/b3h1hf19%28v=vs.110%29.aspx)||
|ator|[Float.Parse](https://msdn.microsoft.com/en-us/library/2thct5cb%28v=vs.110%29.aspx)||
|TrimString|[String.Trim](https://msdn.microsoft.com/en-us/library/t97s7bs3%28v=vs.110%29.aspx)||
|SplitString|[String.Split](https://msdn.microsoft.com/en-us/library/tabh47cf%28v=vs.110%29.aspx)||

** - If custom number formatting is needed, [see here.](https://msdn.microsoft.com/en-us/library/dwhawy9k%28v=vs.110%29.aspx)

###Debug Functions
|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|WriteLog|[Debug.Log](http://docs.unity3d.com/ScriptReference/Debug.Log.html), [Debug.LogError](http://docs.unity3d.com/ScriptReference/Debug.LogError.html), [Debug.LogException](http://docs.unity3d.com/ScriptReference/Debug.LogException.html), [Debug.LogWarning](http://docs.unity3d.com/ScriptReference/Debug.LogWarning.html)||
|RaiseError|[throws](https://msdn.microsoft.com/en-us/library/1ah5wsex.aspx)|More on exception handling [here](https://msdn.microsoft.com/en-us/library/ms173162.aspx)|

###Object Functions
|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|Obj_Delete|[Object.Destroy](http://docs.unity3d.com/ScriptReference/Object.Destroy.html)||
|Obj_IsDeleted|x == null|Destroyed UnityEngine.Objects will return true when null-checked|
|Obj_SetVisible, Obj_IsVisible|renderer.enabled|Objects that can be drawn have a [Renderer](http://docs.unity3d.com/ScriptReference/Renderer.html) component. Enabling/disabling it toggles visibility.|
|Obj_SetRenderPriority, Obj_SetRenderPriorityI, Obj_GetRenderPriority, Obj_GetRenderPriorityI|[renderer.sortingLayerID](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerID.html), [renderer.sortingOrder](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerName.html), [renderer.sortingLayerName](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerName.html)|[Additional information on Sorting Layers](https://unity3d.com/learn/tutorials/modules/beginner/2d/sorting-layers), can also use Z coordinate of position for 3D objects|
|Obj_GetValue, Obj_GetValueD, Obj_SetValue, Obj_SetValueD, Obj_DeleteValue, Obj_IsValueExists|No direct equivalent|Use the provided variables or make your own in your own custom scripts instead|
|Obj_GetType|[Object.GetType](https://msdn.microsoft.com/en-us/library/system.object.gettype%28v=vs.110%29.aspx)||