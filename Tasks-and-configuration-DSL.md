### Configuration
```groovy
fn {
   functionClass           // Entry point class
   functionMethod          // Entry point method
   functionPaths           // Sub-paths the function listens to
}

repositories {
   vaadin.fnproject()      // The FN Project library repository
}

dependencies {
   <configuration> vaadin.api ()                 // Fn Utility API 
   <configuration> vaadin.groovy()               // Supported Groovy version
   <test configuration> vaadin.testingGroovy()   // Supported Groovy Test version
   <test configuration> vaadin.testingCore()     // Fn Testing utilities
   <test configuration> vaadin.testingJunit4()   // Fn Junit4 testing utilites
}

fnDocker {
   functionYaml        // Custom function yaml (Overrides all other settings)
   functionName        // Name of function (overriden by custom yaml)
   triggerName         // Trigger name (overriden by custom yaml)
   triggerPaths        // Trigger path aliases (overriden by custom yaml)
   triggerType         // Type of trigger (overriden by custom yaml)
   idleTimeout         // Idle timeout of function (overriden by custom yaml)
   functionTimeout     // Function timeout (overriden by custom yaml)
}

fnDeploy {
   registry            // The URI for the Docker registry to host the function containers
   api                 // The URL for the target FN Server
}

```


### Tasks

#### fnStart 
Start the local development FN Server
```
Usage: gradle fnStart
```

#### fnStop 
Stop the local development FN Server
```
Usage: gradle fnStop
```

#### fnCreateFunction 
Creates a new FN function
```
Usage: gradle fnCreateFunction [ARGS]

Optional arguments:
  --name          Function entry point classname
  --method        Function entry point method name
  --package       Package where class is placed
```

#### fnDeploy 
Deploys the function to either local FN Server or remote FN Server
```
Usage: gradle fnDeploy
```

#### fnInvoke 
Invokes a deployed function
```
Usage: gradle fnInvoke [ARGS]

Optional arguments:
  --input           Input to send to the function
  --trigger         Trigger of the function to invoke (only relevant for multimodule/multitrigger functions)
  --application     Which application to invoke
  --context         The context of the function
  --requestHeaders  Array of headers to send to the function
  --method          HTTP Method to use for the request
  --parameters      Array of HTTP URL parameters to append to the request url 
```
