The only requirement to use the Gradle plugin is to install **docker** on your local machine. Once you have that done
you can continue with the tutorial.

Now lets create a new project:

In a terminal create a new folder and in that folder create a *build.gradle* file with the following contents:
```
plugins {
  id 'com.devsoap.fn' version '0.1.6'
}

version = '1.0.0'

repositories {
   mavenCentral()
}

fn {
  functionClass = 'MyFunction'
  functionMethod = 'handleRequest'
}

```

Now you are ready to create the function. Next do the following:

In the console type:

```
gradle fnCreateFunction
```

You should now have the following project structure:
```
.
├── build.gradle
└── src
    └── main
        └── java
             └── MyFunction.java

3 directories, 2 files
```

The function that will be created will look like this:
```
import static java.util.Optional.ofNullable;

public class MyFunction {

    public String handleRequest(String input) {
        String name = ofNullable(input).filter(s -> !s.isEmpty()).orElse("world");
        return "Hello, " + name + "!";
    }
}    
```


Start your FN server with by running ``gradle fnStart`` to start the fn server locally.

Once the Fn server is running we can deploy our function there, in the project folder execute the following command to 
package our function in a docker image and deploy it:
```
gradle fnDeploy
```

If everything went well we can now invoke our function with
```
gradle fnInvoke
```
or if you want to provide some input to the function with
```
gradle fnInvoke --input=John
```

> **Development tip**: If you are developing run ``gradle -t fnInvoke`` instead. While that is running you can change 
the source code and Gradle will auto-deploy a new version after every change and invoke it so you can immediately see 
the function result after the change.

> **Development tip**: You can pass headers to the function by using ``--headers=X-foo=bar,X-Other=Baz``.

> **Development tip**: You can pass query parameters to the function by using ``--params=foo=bar,other=baz``
`

If you want to use a browser instead, you can access the function url at ``http://localhost:8080/t/<functionName>/<functionName>``.