For personal note. Carefully review the reference before proceeding.

Reference

https://github.com/apache/beam/blob/master/sdks/go/examples/kafka/taxi.go  
https://docs.google.com/presentation/d/1Kdl-srcL6jvqOa06rRbWzM2ASKIQuUiuycCyHkEgWGw/edit?usp=sharing  
https://beam.apache.org/documentation/runtime/sdk-harness-config/

* [For dev](#for-dev)

## For dev
1. Start expansion service

```
# For dev
./gradlew :sdks:java:io:expansion-service:build
./gradlew :sdks:java:io:expansion-service:runExpansionService -PconstructionService.port=<port_num>
```

2. Prepare sdk harness container

One should carefully review the online doc for deployment model.

https://beam.apache.org/documentation/runtime/sdk-harness-config/

```
export DOCKER_ROOT="Your Docker Repository Root"
# Either a OR b
a. ./gradlew :sdks:go:container:docker -Pdocker-repository-root=$DOCKER_ROOT -Pdocker-tag=latest
b. ./gradlew :sdks:java:container:java8:docker -Pdocker-repository-root=$DOCKER_ROOT -Pdocker-tag=latest
```

3. Run program
```
cd sdks/go

# If 'a' above
go run YOUR_GO_PROGRAM --sdk_harness_container_image_override=".*java.*,${DOCKER_ROOT}/beam_java8_sdk:latest"

# If 'b' above
go run YOUR_GO_PROGRAM --environment_type=DOCKER --environement_config=apache/beam_go_sdk:latest
 
```