The project is based on the maven structure:

```
DemoGame
|_ src
|   |_ main
|   |   |_ java
|   |   |_ docs
|   |   |_ resources
|   |_ test
|      |_ java
|      |_ resources
|_ .travis.yml
|_ .gitignore
|_ CODE_OF_CONDUCT.md
|_ LICENSE
|_ pom.xml
|_ README.md
```

To build the project:

    $> mvn clean install

To run the project

    $> mvn exec:java

or you can run with the java command:

    $> java -jar target/DemoGame-0.0.1-SNAPSHOT-shaded.jar

and then a great window open !

![A fantastic screenshot](https://raw.githubusercontent.com/mcgivrer/demogame/develop/src/docs/images/screen-2.png)

_figure 1 - the fantastic screenshot_
