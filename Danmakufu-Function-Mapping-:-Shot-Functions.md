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
