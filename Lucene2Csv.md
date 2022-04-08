* Lucene2Csv 

 read from Lucene index and write as a CSV file
 
### Contents [link](https://github.com/fereira/javadev/tree/main/Lucene2Csv) 
- `src/main` source code
- `pom.xml` maven build file
- `nalt.csv` csv file for testing
- `scripts` shell scripts for testing

### Setup/Configuration

none

### Building
  
Use maven to compile the code
    
```mvn compile```

### Running/Testing

```
cd scripts
sh Lucene2Csv.sh
```

### Dependencies

- [Java 11 runtime ](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/what-is-corretto-11.html)
- [Maven 3](https://maven.apache.org/docs/history.html)
- The Bash shell. 
- an existing lucene instance
