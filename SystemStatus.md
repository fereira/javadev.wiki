# SystemStatus

SystemStatus demo

### Contents [link](https://github.com/fereira/javadev/tree/main/SystemStatus) 
- `src/main` source code
- `src/test` junit tests
- `pom.xml` maven build file
- `scripts` shell scripts for testing

### Setup

none

### Building
  
Use maven to compile the code
    
```mvn compile```

### Running

```
cd scripts
sh ListBuckets.sh
sh ListObjects.sh
sh DownloadObject.sh
```

### Dependencies

- [Java 11 runtime ](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/what-is-corretto-11.html)
- [Maven 3](https://maven.apache.org/docs/history.html)
- The Bash shell. 
