# jQuery Learning Notes

## [What is $document ready function in jquery](what-is-documentreadyfunction-in-jquery/README.md)
### The Problem
The .load(), .unload(), and .error() shorthand methods were deprecated way back in jQuery 1.8 and were completely removed in jQuery 3.0.

In jQuery 3.x, when you call $(window).load(...), jQuery no longer recognizes it as an event binder. Instead, it interprets it as an attempt to use the ajax .load() method (which pulls HTML from a URL string). Because window is an object and not a URL string, jQuery's internal code tries to parse it using .indexOf(), causing it to crash and throw the error.

### The Fix
To fix this, swap out the deprecated .load() method for the standard .on('load', ...) method.