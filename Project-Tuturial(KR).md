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