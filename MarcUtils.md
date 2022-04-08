# MarcUtils  

Utilities for managing Marc format

### Contents [link](https://github.com/fereira/javadev/tree/main/ESDemo) 
- `src/main` source code
- `src/test` junit tests
- `pom.xml` maven build file
- `scripts` shell scripts for testing

### Setup/Configuration

none

### Building
  
Use maven to compile the code
    
```mvn compile```

### Running/Testing

```
cd scripts
```

sh MarcToJson.sh

usage: MarcToJson
 -D,--debug        turn on debug output
 -f,--file <arg>   marc file (REQUIRED)

e.g sh MarchToJson.sh -f harrass.mrc

also, see junit tests in src/test/java

### Dependencies

- [Java 11 runtime ](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/what-is-corretto-11.html)
- [Maven 3](https://maven.apache.org/docs/history.html)
- The Bash shell. 




