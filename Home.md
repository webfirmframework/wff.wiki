# Web Firm Framework
######module : wffweb
wffweb is one of the modules of webfirmframework, [read more...](https://webfirmframework.github.io/)

This is a light weight framework which can be run on any [low cost low memory servers](http://www.mochasupport.com/aff/idevaffiliate.php?id=6128&url=240).

### [wffweb-2.0.0 is released, want to know what's new in it?](https://www.youtube.com/watch?v=UWoNliHOy6A)
##### [check out wffweb-2.x.x sample project](https://github.com/webfirmframework/tomcat-8-wffweb-demo-apps)
The below wff java code 
```
Html html = new Html(null) {{
	new Head(this);
	new Body(this) {{
		new Div(this);
	}};
}};
html.setPrependDocType(true);
System.out.println(html.toHtmlString());
```
will generate
```
<!DOCTYPE html>
<html>
 <head></head> 
 <body> 
  <div></div>  
 </body>
</html>
```
[Check out this online tool provided in webfirmframework.com](http://webfirmframework.com)
