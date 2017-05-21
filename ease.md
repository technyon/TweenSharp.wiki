## Keyword: ease

Defines the ease function to use.

Parameter: TSEase.EaseFunction

Example: "ease", Quad.EaseOut

This selects a quad-ease-out easing function.

     TweenSharp tween = new TweenSharp(gameObject, 5f, new Dictionary<string, object>() { 
        {"x", 8f}, 
        {"ease", Quad.EaseOut} 
     });

