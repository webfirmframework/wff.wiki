# Web Firm Framework
###### module : wffweb
wffweb is one of the modules of webfirmframework, is a light weight java framework which can be run on any low memory servers, [read more in documentation...](https://webfirmframework.github.io/)

#### [Register in wff hub for template reference and more!](http://hub.webfirmframework.com). It's built by wffweb-3.x.x
#### [check out wffweb-3.x.x main features?](https://www.youtube.com/watch?v=7h1iKVViKE0)
##### [check out wffweb-3.x.x sample project](https://github.com/webfirmframework/minimal-production-ready-projects)
##### check out this demo app deployed at [https://wffweb.herokuapp.com](https://wffweb.herokuapp.com)

The below wff java code 
```
Html rootTag = new Html(null).give(html -> {
    new Head(html);
    new Body(html).give(body -> {
        new Div(body);
    });
});
rootTag.setPrependDocType(true);
System.out.println(html.toHtmlString(true));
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
