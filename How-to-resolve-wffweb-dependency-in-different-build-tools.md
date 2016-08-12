### Apache Buildr
```
'com.webfirmframework:wffweb:jar:1.1.4'
```

### Gradle Grails
```
compile 'com.webfirmframework:wffweb:1.1.4'
```

### Groovy Grape
```
@Grapes( 
@Grab(group='com.webfirmframework', module='wffweb', version='1.1.4') 
)
```

### ivy
```
<dependency org="com.webfirmframework" name="wffweb" rev="1.1.4" />
```

### Leiningen
```
[com.webfirmframework/wffweb "1.1.4"]
```

### maven
```
<dependencies>
    <dependency>
        <groupId>com.webfirmframework</groupId>
        <artifactId>wffweb</artifactId>
        <version>1.1.4</version>
    </dependency>
</dependencies>
```
##### To automatically resolve with the latest version

```
<dependencies>
    <dependency>
        <groupId>com.webfirmframework</groupId>
        <artifactId>wffweb</artifactId>
        <version>RELEASE</version>
    </dependency>
</dependencies>
```


### Scala SBT
```
libraryDependencies += "com.webfirmframework" % "wffweb" % "1.1.4"
```