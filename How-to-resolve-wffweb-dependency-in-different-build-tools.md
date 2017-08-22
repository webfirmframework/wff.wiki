### Apache Buildr
```
'com.webfirmframework:wffweb:jar:2.1.12'
```

### Gradle Grails
```
compile 'com.webfirmframework:wffweb:2.1.12'
```

### Groovy Grape
```
@Grapes( 
@Grab(group='com.webfirmframework', module='wffweb', version='2.1.12') 
)
```

### ivy
```
<dependency org="com.webfirmframework" name="wffweb" rev="2.1.12" />
```

### Leiningen
```
[com.webfirmframework/wffweb "2.1.12"]
```

### maven
```
<dependencies>
    <dependency>
        <groupId>com.webfirmframework</groupId>
        <artifactId>wffweb</artifactId>
        <version>2.1.12</version>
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
libraryDependencies += "com.webfirmframework" % "wffweb" % "2.1.12"
```