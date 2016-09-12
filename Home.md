# Web Firm Framework
######module : wffweb

Web Firm Framework is a java framework to build web applications. The advantage of using this framework is its ability to generate html and css dynamically. In version-1.0.0, it is providing features to generate html & css dynamically and some other sophisticated features for ui development. It also provides some inbuilt support for optimized html/css output. It supports html5 and css3 for the ui generation. As it is java framework we don’t have to keep any separate html/css files, instead we are keeping java files for ui (for html/css generation). A simple rest api or even servlet support is enough to create web applications with this framework. The performance rate will be very high with applications developed by this framework.

### Whom is this framework for?
Developers who want to be a designer to develop very complex ui.

### What are the advantages of this framework over other ui frameworks?
In other ui development frameworks, the developer may face some helpless situations to satisfy some ui features because of their limited control to the developer, in this framework the developer has full control over html & css generation. In other frameworks, the html to java data structure will be different so the developer has to keep different logic in the code, but in this framework the code format is similar to html hierarchy so the developer is able to make a one to one mapping with html to java with less modifications. This is the first framework which provides coding structure similar to html hierarchy therefore it is more readable than other web frameworks. An html to wff java code conversion tool is also provided in [webfirmframework.com](http://webfirmframework.com) website, [watch on youtube](https://www.youtube.com/watch?v=iM3L2X1jQww). In some complex ui development cases, we may have to keep a dedicated designer to develop the design html/css and the designer may be unaware of Java, in such cases we can convert these designed html/css to the corresponding webfirm java code. The designer will be able to understand the output html/css even if he/she doesn’t know the java because of the webfirm java code structure. This framework is very powerful when we want to generate css/html code specific to device/locale. See the code samples to understand how. It supports css3 and html5 and also a way to use custom css/html tags so that you will not have to wait for a new release to use new html tag or css.

This is a light weight framework so you can build complete web application alone with this framework which can be run on any [low cost low memory servers](http://www.mochasupport.com/aff/idevaffiliate.php?id=6128&url=240).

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
