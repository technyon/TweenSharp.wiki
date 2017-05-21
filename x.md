## Plugin x

Tweens the x-coordinate of a GameObject, Transform or RectTransform. If the target object is a GameObject, the plugin uses rectTransform.AnchoredPosition if the GameObject has a RectTransform, otherwise transform.Position.

# Example

In the example below, the x-coordinate of the object is tweened from its current position to 8.

	 TweenSharp tween = new TweenSharp(gameObject, 5f, new Dictionary<string, object>() { 
	    {"x",8f}, 
	 });