###Index
1. [Math Functions](https://github.com/james7132/DanmakuUnity2D/wiki/Danmakufu-Function-Mapping#math-functions)
2. [Shot Functions](https://github.com/james7132/DanmakuUnity2D/wiki/Danmakufu-Function-Mapping#shot-functions)
3. [Object Functions](https://github.com/james7132/DanmakuUnity2D/wiki/Danmakufu-Function-Mapping#object-functions)
 1. [General Object Functions](https://github.com/james7132/DanmakuUnity2D/wiki/Danmakufu-Function-Mapping#general-object-functions)
 2. [Object Shot Functions](https://github.com/james7132/DanmakuUnity2D/wiki/Danmakufu-Function-Mapping#object-shot-functions)


#Math Functions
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

#Shot Functions

|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|DeleteShotAll|Projectile.DeactivateAll||
|DeleteShotInCircle|Currently no equivalent||
|CreateShotA1|DanmakuField.FireLinear, AttackPattern.FireLinear||
|CreateShotA2|DanmakuField.FireLinear, AttackPattern.FireLinear|Acceleration added via AccelerationController|
|CreateShotOA1|Currently no equivalent||
|CreateShotB1|Currently no equivalent||
|CreateShotB2|Currently no equivalent||
|CreateShotOB2|Currently no equivalent||
|CreateLooseLaserA1|Currently no equivalent|TO IMPLEMENT: Lasers||
|CreateStraightLaserA1|Currently no equivalent|TO IMPLEMENT: Lasers||
|CreateCurveLaserA1|Currently no equivalent|TO IMPLEMENT: Lasers||
|SetShotIntersectionCircle|No equivalent|[See here about collision detection](https://github.com/james7132/DanmakuUnity2D/wiki/DanmakuUnity2D-for-Danmakufu-Users#collision-detection)|
|SetShotIntersectionLine|No equivalent|[See here about collision detection](https://github.com/james7132/DanmakuUnity2D/wiki/DanmakuUnity2D-for-Danmakufu-Users#collision-detection)|
|GetShotIdInCircleA1|Currently no equivalent||
|GetShotIdInCircleA2|Currently no equivalent||
|GetShotCount|Projectile.TotalCount, Projectile.ActiveCount|No distinction between player and enemy, so setting the target is not allowed|
|SetShotAutoDeleteClip|DanmakuField.ClipBoundary|Is a ratio to field size, not absolute distance|
|GetShotDataInfoA1|No equivalent|Use other functions, fields, and properties|
|StartShotScript|No equivalent||

#Object Functions
##General Object Functions
|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|Obj_Delete|[Object.Destroy](http://docs.unity3d.com/ScriptReference/Object.Destroy.html)||
|Obj_IsDeleted|x == null|Destroyed UnityEngine.Objects will return true when null-checked|
|Obj_SetVisible, Obj_IsVisible|renderer.enabled|Objects that can be drawn have a [Renderer](http://docs.unity3d.com/ScriptReference/Renderer.html) component. Enabling/disabling it toggles visibility.|
|Obj_SetRenderPriority, Obj_SetRenderPriorityI, Obj_GetRenderPriority, Obj_GetRenderPriorityI|[renderer.sortingLayerID](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerID.html), [renderer.sortingOrder](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerName.html), [renderer.sortingLayerName](http://docs.unity3d.com/ScriptReference/Renderer-sortingLayerName.html)|[Additional information on Sorting Layers](https://unity3d.com/learn/tutorials/modules/beginner/2d/sorting-layers), can also use Z coordinate of position for 3D objects|
|Obj_GetValue, Obj_GetValueD, Obj_SetValue, Obj_SetValueD, Obj_DeleteValue, Obj_IsValueExists|No direct equivalent|Use the provided variables or make your own in your own custom scripts instead|
|Obj_GetType|[Object.GetType](https://msdn.microsoft.com/en-us/library/system.object.gettype%28v=vs.110%29.aspx)||

##Object Shot Functions

|Danmakufu Function|DanmakuUnity2D Function|Notes|
|:--|:--|:--|
|ObjShot_Create|Projectile.Get||
|ObjShot_Regist|Projectile.Activate||
|ObjShot_SetAutoDelete|Projectile.BoundsCheck||
|ObjShot_FadeDelete|Currently no equivalent||
|ObjShot_SetDeleteFrame|Currently no equivalent||
|ObjShot_SetDelay|Currently no equivalent||
|ObjShot_SetSpellResist|Currently no equivalent||
|ObjShot_SetGraphic|Projectile.Sprite||
|ObjShot_SetSourceBlendType|Projectile.Material|Swapping material changes rendering behavior. *|
|ObjShot_SetDamage|Projectile.Damage||
|ObjShot_SetPenetration|Currently no equivalent|
|ObjShot_SetEraseShot|No equivalent|See note below. **|
|ObjShot_SetSpellFactor|Currently no equivalent||
|ObjShot_ToItem|Currently no equivalent||
|ObjShot_AddShotA1|
|ObjShot_AddShotA2|
|ObjShot_SetIntersectionCircleA1|Projectile.ColliderRaidus|See note about collision detection below. **|
|ObjShot_SetIntersectionCircleA2|Projectile.ColliderRaidus, Projectile.ColliderOffset|See note about collision detection below. **|
|ObjShot_SetIntersectionLine|No equivalent|See note about collision detection below. **|
|ObjShot_SetIntersectionEnable|Projectile.CollisionCheck||
|ObjShot_SetItemChange|Currently no equivalent||
|ObjShot_GetDamage|Projectile.Damage||
|ObjShot_GetPenetration|Currently no equivalent||
|ObjShot_GetDelay|Currently no equivalent||
|ObjShot_IsSpellResist|Currently no equivalent||
|ObjShot_GetImageID|Projectile.Sprite||
|ObjLaser_SetLength|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjLaser_SetRenderWidth|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjLaser_SetIntersectionWidth|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjLaser_SetGrazeInvalidFrame|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjLaser_SetInvalidLength|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjLaser_GetLength|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjStLaser_SetAngle|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjStLaser_GetAngle|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjStLaser_SetSource|Currently no equivalent|TO IMPLEMENT: Lasers|
|ObjCrLaser_SetTipDecrement|Currently no equivalent|TO IMPLEMENT: Lasers|
