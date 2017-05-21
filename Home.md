### Tween# Wiki

## Keywords
[ease](ease)<br>
[delay](delay)<br>
[onComplete](onComplete)<br>
[onCompleteParams](onCompleteParams)<br>
onUpdate
onUpdateParams

## Properties
Action onComplete<br>
Action<object> onCompleteArg<br>
object onCompleteParams<br>
float Progress
bool Paused
bool reversed

Action onUpdate
Action<object> onUpdateArg
object onUpdateParams

## Methods
void Restart

## Static Methods
DC DelayedCall(float delay, Action callback)
DC DelayedCall(float delay, Action<object> callback, object pars)
void KillAllDelayedCallsTo(Action callback)
void KillAllDelayedCallsTo(Action<object> callback)
void Activate(Type pluginType)