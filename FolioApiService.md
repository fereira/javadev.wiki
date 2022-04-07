## FolioApiService

Service methods for accessing the Folio api

### Contents [link](https://github.com/fereira/javadev/tree/main/FolioApiService) 
- `src/main` source code
- `src/test` junit tests
- `pom.xml` maven build file
- `output` output directory for results of tests

### Setup/Configuration

Copy `application.properties.example` to  `application.properties` and edit credentials

### Building
  
Use maven to compile the code
    
```mvn compile```

### Testing

work in progress...many will fail

```
mvn -DskipTests=false package
```

### Dependencies

- [Java 11 runtime ](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/what-is-corretto-11.html)
- [Maven 3](https://maven.apache.org/docs/history.html)
- a Folio test instance
