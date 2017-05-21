## Keyword: ease

Defines the ease function to use.

Parameter: TSEase.EaseFunction

Example: 
     "ease", Quad.EaseOut

     TweenSharp tween = new TweenSharp(gameObject, 5f, new Dictionary<string, object>() { 
        {"x", (object)8f}, 
        {"ease", Quad.EaseOut} 
     });

