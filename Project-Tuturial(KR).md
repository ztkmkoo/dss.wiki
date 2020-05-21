## 시작하기

### setup

자신의 빌드툴에 따라서 아래와 같이 설정합니다.

1. Maven dependency

``` xml
<dependency>
    <groupId>io.github.ztkmkoo</groupId>
    <artifactId>dss-server</artifactId>
    <version>0.0.2</version>
</dependency>
```

2. Gradle dependency

``` groovy
compile group: 'io.github.ztkmkoo', name: 'dss-server', version: '0.0.2'
```

### start

1. start server

code:
``` java
package org.example.example;

import com.ztkmkoo.dss.server.rest.DssRestServer;

/**
 * Project: dss-server-example
 * Created by: @ztkmkoo(ztkmkoo@gmail.com)
 * Date: 20. 5. 22. 오전 12:50
 */
public class Application {

    public static void main(String[] args) throws InterruptedException {
        DssRestServer dssRestServer = new DssRestServer("127.0.0.1", 8181);
        dssRestServer.start();
    }
}
```

console log:
``` bash
/usr/lib/jvm/java-1.8.0-openjdk-amd64/bin/java -javaagent:/home/kebron/Documents/idea/idea-IC-193.5662.53/lib/idea_rt.jar=36299:/home/kebron/Documents/idea/idea-IC-193.5662.53/bin -Dfile.encoding=UTF-8 -classpath /usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/charsets.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/cldrdata.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/dnsns.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/icedtea-sound.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/jaccess.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/localedata.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/nashorn.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/sunec.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/sunjce_provider.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/sunpkcs11.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/ext/zipfs.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/jce.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/jsse.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/management-agent.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/resources.jar:/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre/lib/rt.jar:/home/kebron/Documents/projects/dss-server-example/target/classes:/home/kebron/.m2/repository/io/github/ztkmkoo/dss-server/0.0.2/dss-server-0.0.2.jar:/home/kebron/.m2/repository/io/github/ztkmkoo/dss-core/0.0.1-SNAPSHOT/dss-core-0.0.1-SNAPSHOT.jar:/home/kebron/.m2/repository/io/github/ztkmkoo/dss-common/0.0.1-SNAPSHOT/dss-common-0.0.1-SNAPSHOT.jar:/home/kebron/.m2/repository/io/netty/netty-all/4.1.45.Final/netty-all-4.1.45.Final.jar:/home/kebron/.m2/repository/com/fasterxml/jackson/core/jackson-core/2.10.2/jackson-core-2.10.2.jar:/home/kebron/.m2/repository/com/fasterxml/jackson/core/jackson-databind/2.10.2/jackson-databind-2.10.2.jar:/home/kebron/.m2/repository/com/fasterxml/jackson/core/jackson-annotations/2.10.2/jackson-annotations-2.10.2.jar:/home/kebron/.m2/repository/com/typesafe/akka/akka-actor-typed_2.13/2.6.3/akka-actor-typed_2.13-2.6.3.jar:/home/kebron/.m2/repository/org/scala-lang/scala-library/2.13.1/scala-library-2.13.1.jar:/home/kebron/.m2/repository/com/typesafe/akka/akka-actor_2.13/2.6.3/akka-actor_2.13-2.6.3.jar:/home/kebron/.m2/repository/com/typesafe/config/1.4.0/config-1.4.0.jar:/home/kebron/.m2/repository/org/scala-lang/modules/scala-java8-compat_2.13/0.9.0/scala-java8-compat_2.13-0.9.0.jar:/home/kebron/.m2/repository/com/typesafe/akka/akka-slf4j_2.13/2.6.3/akka-slf4j_2.13-2.6.3.jar:/home/kebron/.m2/repository/org/slf4j/slf4j-api/1.7.30/slf4j-api-1.7.30.jar org.example.example.Application
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
SLF4J: Failed to load class "org.slf4j.impl.StaticMDCBinder".
SLF4J: Defaulting to no-operation MDCAdapter implementation.
SLF4J: See http://www.slf4j.org/codes.html#no_static_mdc_binder for further details.
May 22, 2020 12:52:48 AM io.netty.handler.logging.LoggingHandler channelRegistered
INFO: [id: 0xaa1547e9] REGISTERED
May 22, 2020 12:52:48 AM io.netty.handler.logging.LoggingHandler bind
INFO: [id: 0xaa1547e9] BIND: /127.0.0.1:8181
May 22, 2020 12:52:48 AM io.netty.handler.logging.LoggingHandler channelActive
INFO: [id: 0xaa1547e9, L:/127.0.0.1:8181] ACTIVE
```