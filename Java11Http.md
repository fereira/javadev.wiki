# Java11Http 

Examples of java 11 native http clients

### Contents [link](https://github.com/fereira/javadev/tree/main/Java11Http) 
- `src/main` source code 
- `pom.xml` maven build file
- `scripts` shell scripts for testing

### Setup/Configuration

none

### Building
  
Use maven to compile the code
    
```mvn compile```

### Running

```
cd scripts
```

There are several scripts whch can be invoked test different types of Http Cllients

```
sh HttpClientAsynchronous.sh
sh HttpClientAuthentication.sh
sh HttpClientCustomExecutor.sh
sh HttpClientExample.sh
sh HttpClientPostForm.sh
sh HttpClientPostJSON.sh
sh HttpClientSynchronous.sh
```

### Dependencies

- [Java 11 runtime ](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/what-is-corretto-11.html)
- [Maven 3](https://maven.apache.org/docs/history.html)
