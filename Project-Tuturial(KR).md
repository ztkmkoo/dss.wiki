## 시작하기

### 1.setup

자신의 빌드툴에 따라서 아래와 같이 설정합니다.

1.1. Maven dependency

``` xml
<dependency>
    <groupId>io.github.ztkmkoo</groupId>
    <artifactId>dss-server</artifactId>
    <version>0.0.2</version>
</dependency>
```

1.2. Gradle dependency

``` groovy
compile group: 'io.github.ztkmkoo', name: 'dss-server', version: '0.0.2'
```

### 2.start

2.1. start server

빠르게 서버를 실행해봅니다.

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
```
May 22, 2020 12:52:48 AM io.netty.handler.logging.LoggingHandler channelRegistered
INFO: [id: 0xaa1547e9] REGISTERED
May 22, 2020 12:52:48 AM io.netty.handler.logging.LoggingHandler bind
INFO: [id: 0xaa1547e9] BIND: /127.0.0.1:8181
May 22, 2020 12:52:48 AM io.netty.handler.logging.LoggingHandler channelActive
INFO: [id: 0xaa1547e9, L:/127.0.0.1:8181] ACTIVE
```

telnet test:
``` bash
kebron@kebron-14Z970-GA5HK:~$ telnet 127.0.0.1 8181
Trying 127.0.0.1...
Connected to 127.0.0.1.
Escape character is '^]'.
```