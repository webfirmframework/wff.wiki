# Web Firm Framework
###### module : wffweb
wffweb is one of the modules of webfirmframework, is a light weight java framework which can be run on any [low cost low memory servers](http://www.mochasupport.com/aff/idevaffiliate.php?id=6128&url=240), [read more...](https://webfirmframework.github.io/)

#### [Register in wff hub for template reference and more!](http://hub.webfirmframework.com). It's built by wffweb-2.x.x
#### [check out wffweb-2.x.x main features?](https://www.youtube.com/watch?v=UWoNliHOy6A)
##### [check out wffweb-2.x.x sample project](https://github.com/webfirmframework/tomcat-8-wffweb-demo-apps)
##### check out this demo app deployed at [https://wffweb.herokuapp.com](https://wffweb.herokuapp.com)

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
[Check out how to convert html to wff java code](https://www.youtube.com/watch?v=iM3L2X1jQww)
