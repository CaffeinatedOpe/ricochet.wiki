In your configuration toml, you'll need a `[paths]` header. This is required, and your instances will crash without it. The syntax for paths is `subdirectory = 'target'`, where "subdirectory" is replaced by the path following the slash in your url, and "target" is the page you want
the path to redirect to.
<br/>  
Example:
```
[paths]
blog = 'https://caffeinatedope.net/blog'
github = 'https://github.com/CaffeinatedOpe/ricochet'
```
Behavior, assuming base url is ricochet.caffeinatedope.net:  
- going to `ricochet.caffeinatedope.net/blog` leads to `https://caffeinatedope.net/blog`
- going to `ricochet.caffeinatedope.net/github` leads to `https://github.com/CaffeinatedOpe/ricochet`
<br/>
That's... that's really it, honestly. Pretty basic at the moment.