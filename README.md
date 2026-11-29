# Applet Framework

A modular development framework built on Java and Spring Boot for enterprise business systems and IoT platforms. It provides end-to-end support from foundational components and common business capabilities to technology integrations, helping developers reduce redundant work and improve development efficiency and project maintainability.

The framework covers **Java 8, 17, and 25** as well as **Spring Boot 2, 3, and 4** versions, organizing modules around different project tech stacks and upgrade requirements to support both legacy project maintenance and new project development. Using a layered, modular architecture, it decouples foundational utilities, common features, business capabilities, and underlying technical implementations, allowing features to be introduced on demand via independent Spring Boot Starters without unnecessary dependency coupling.

It offers rich common capabilities, including login authentication and OAuth2, third-party login, request parameter encryption/decryption, API rate limiting, distributed locks, duplicate submission prevention, internationalization and time zone handling, message queues, MQTT, Modbus data acquisition, WebSocket, video stream pushing, scheduled tasks, multi-tenancy, operation logs and SQL logs, and monthly table creation and data writing. It also integrates common technical components such as **OSS object storage, Excel/CSV data processing, Redis, Redisson, Jackson, and MyBatis-Plus**, reducing the effort of repeatedly integrating and maintaining infrastructure across projects.

The framework emphasizes **extensibility, technical decoupling, and real-world project reuse**. Through unified service interfaces that encapsulate core capabilities—such as authentication, user services, request encryption/decryption, initialization workflows, and message production/consumption—business projects can replace default implementations or plug in custom logic. At the same time, it unifies base configurations, request contexts, exception handling, and common utilities so modules can evolve independently and adapt to varied business combination requirements.

Whether for traditional Java backend services, enterprise business systems, or IoT platforms involving device onboarding, data acquisition, and real-time communication, teams can select the appropriate modules to build a reusable, extensible, and easily maintainable application foundation.

> **语言切换：** [简体中文](./README-CN.md)

### Tech Stack

<p>
<img src="https://img.shields.io/badge/Java-8%20%7C%2017%20%7C%2025-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/Spring%20Boot-2.x%20%7C%203.x%20%7C%204.x-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
<img src="https://img.shields.io/badge/MyBatis--Plus-ORM-blue?style=flat-square" alt="MyBatis-Plus">
<img src="https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
<img src="https://img.shields.io/badge/Redisson-Distributed%20Locks-red?style=flat-square" alt="Redisson">
<img src="https://img.shields.io/badge/Jackson-JSON-000000?style=flat-square&logo=jackson&logoColor=white" alt="Jackson">
<img src="https://img.shields.io/badge/Vert.x-Event--Driven-782A90?style=flat-square" alt="Vert.x">
<img src="https://img.shields.io/badge/Sa--Token-Authentication-1677FF?style=flat-square" alt="Sa-Token">
<img src="https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven">
</p>

### Features & Protocols

<p>
<img src="https://img.shields.io/badge/MQTT-IoT%20Messaging-660066?style=flat-square" alt="MQTT">
<img src="https://img.shields.io/badge/Modbus-Data%20Acquisition-00599C?style=flat-square" alt="Modbus">
<img src="https://img.shields.io/badge/WebSocket-Realtime-010101?style=flat-square" alt="WebSocket">
<img src="https://img.shields.io/badge/OAuth2-Authorization-3C873A?style=flat-square" alt="OAuth2">
<img src="https://img.shields.io/badge/OSS-Object%20Storage-orange?style=flat-square" alt="OSS">
<img src="https://img.shields.io/badge/Excel-Import%20%26%20Export-217346?style=flat-square" alt="Excel">
<img src="https://img.shields.io/badge/CSV-Data%20Processing-217346?style=flat-square" alt="CSV">
<img src="https://img.shields.io/badge/SM2%20%2F%20SM4-Chinese%20Crypto-C41E3A?style=flat-square" alt="SM2 and SM4">
<img src="https://img.shields.io/badge/AES%20%2B%20RSA-Data%20Encryption-00599C?style=flat-square" alt="AES and RSA">
</p>

### Framework Capabilities

<p>
<img src="https://img.shields.io/badge/Spring%20Boot%20Starter-Modular-6DB33F?style=flat-square" alt="Spring Boot Starter">
<img src="https://img.shields.io/badge/Multi--Tenant-Multi%20Tenant-5C6BC0?style=flat-square" alt="Multi Tenant">
<img src="https://img.shields.io/badge/Distributed%20Lock-Distributed%20Lock-red?style=flat-square" alt="Distributed Lock">
<img src="https://img.shields.io/badge/Rate%20Limiting-Rate%20Limiting-orange?style=flat-square" alt="Rate Limiting">
<img src="https://img.shields.io/badge/Internationalization-i18n-00897B?style=flat-square" alt="Internationalization">
<img src="https://img.shields.io/badge/Scheduled%20Tasks-Scheduled%20Tasks-7952B3?style=flat-square" alt="Scheduled Tasks">
<img src="https://img.shields.io/badge/Operation%20Log-Operation%20Log-607D8B?style=flat-square" alt="Operation Log">
<img src="https://img.shields.io/badge/SQL%20Log-SQL%20Log-607D8B?style=flat-square" alt="SQL Log">
<img src="https://img.shields.io/badge/Third--Party%20Login-Third%20Party%20Login-1677FF?style=flat-square" alt="Third Party Login">
<img src="https://img.shields.io/badge/Video%20Streaming-Video%20Streaming-7952B3?style=flat-square" alt="Video Streaming">
<img src="https://img.shields.io/badge/Monthly%20Table-Monthly%20Table-0288D1?style=flat-square" alt="Monthly Table">
</p>

### Maven Usage

To import framework modules via Maven, use the following coordinates:

- **GroupId**: `cn.sinozg.applet`
- **ArtifactId**: Target module name
- **Version**: Release version of the corresponding module

Add the dependency to your project's `pom.xml`:

```xml
<dependency>
    <groupId>cn.sinozg.applet</groupId>
    <artifactId>module-name</artifactId>
    <version>version</version>
</dependency>
```

Click the badge below to view Applet Framework modules and version information on MvnRepository:

[![MvnRepository](https://img.shields.io/badge/MvnRepository-applet-blue?style=flat-square)](https://mvnrepository.com/artifact/cn.sinozg.applet)

#### Core Common Capabilities
##### Implemented Features

- 1. Login (username/password, mini-program login & registration, and other login modes), user token, and user info caching;
- 2. Login logs and operation log recording;
- 3. Duplicate submission prevention, image URL conversion, standard data translation, and operation logs:
  - Image URL conversion: use the `@PicUrl` annotation with prefix `app.font-url`
  - Duplicate submission prevention: `@RepeatSubmit`
  - Standard data translation: `DictUtil`, with annotations on response fields such as `@DictTrans(type = DictType.GENDER)`
  - Operation logging: `@OptLog`
- 4. Core framework configurations: Redis, Redisson, MyBatis-Plus, Jackson, and Swagger;
- 5. Global exception handling;
- 6. Mini-program payment: payment, payment callbacks, refunds, and refund callbacks — `PaymentService` needs to implement `FrameworkPayService`;
- 7. Account login requires implementing `FrameworkUserLoginService`;
- 8. WeChat/Tencent server integration and operation log recording require implementing `FrameworkService`;
- 9. Basic utility classes.

##### Overall Project Structure
Output using command `tree >> F:\down\tree.txt`  
macOS: `tree -L 2`
```json
├─applet-base Base module
├─applet-fun Utilities & core abstractions
│  ├─applet-annotation Annotations
│  ├─applet-spring Spring integration
│  ├─applet-instruct Command encoding & decoding
│  ├─applet-login-base Login foundation
│  ├─applet-mq Message queue foundation
│  ├─applet-tencent Tencent / WeChat utilities
│  └─applet-tool Custom utility classes
└─applet-starter Starter plugins
    ├─applet-job-boot-starter Scheduled jobs
    ├─applet-license-client-boot-starter License client
    ├─applet-login-mini-boot-starter Mini-program login
    ├─applet-login-oauth-boot-starter OAuth2 authorization
    ├─applet-login-other-boot-starter Other logins (Apple, Google, Facebook, GitHub, Gitee, WeChat)
    ├─applet-login-pwd-boot-starter Password login
    ├─applet-login-scan-boot-starter QR code login
    ├─applet-monthly-table-boot-starter Monthly table creation & writing
    ├─applet-modbus-boot-starter Modbus data acquisition
    ├─applet-mq-vertx-boot-starter Vert.x message queue
    ├─applet-mqtt-vertx-boot-starter Vert.x MQTT
    ├─applet-opt-log-boot-starter Operation log recording
    ├─applet-oss-boot-starter Object storage implementation
    ├─applet-poi-boot-starter Excel processing
    ├─applet-sa-boot-starter Sa-Token authentication & authorization
    ├─applet-sql-log-boot-starter SQL log printing
    ├─applet-tenant-boot-starter Multi-tenancy
    ├─applet-vmt-boot-starter Video stream pushing
    ├─applet-web-boot-starter Web service
    └─applet-ws-vertx-boot-starter Vert.x WebSocket
```

##### Module Overview & Usage
###### ***base*** Base Module
> Includes: utilities, constants, global exceptions
- 1. Utilities: combinations/permutations, numeric calculation, password strength, date operations, file operations, HTTP requests, ID card validation, JSON, object (POJO) operations, threads, Snowflake ID, and custom utilities
- 2. Constants: base constants, Redis keys, custom headers, Jackson object mapper

###### ***annotation*** Annotations
> Includes:
- 1. Standard data translation
- 2. Internationalization (i18n) for response fields requiring translation
- 3. JSON fields with automatic assembly from database JSON columns
- 4. Image display URLs
- 5. API rate limiting
- 6. Distributed locks
- 7. Custom regex validation
- 8. API/form duplicate submission prevention
- 9. Internationalized time zone (request input)
- 10. Internationalized time zone (response output)

###### ***instruct*** Command Encoding & Decoding
> Encodes and decodes commands using annotations.

###### ***login-base*** Login Foundation

###### ***mq*** Message Queue
> Message object abstractions

Requires implementing `MqConsumer` and `MqProducer`.

###### ***Tencent*** Tencent / WeChat Integration
> WeChat Pay and WeChat server verification

###### ***spring*** Spring Framework Integration
- 1. Configures Jackson, Redis, Redisson, and HTTP SSL client certificates
- 2. Reads custom system configuration properties
- 3. Defines base API request/response parameters and underlying framework parameters
- 4. Manages thread-local context for user, locale, trace ID, etc.
- 5. Base class for dynamic scheduled tasks
- 6. Core service implementations:
  - a. Request parameter encryption/decryption: Chinese cryptographic standards (SM) or AES+RSA (default is AES+RSA; switch to SM via `app.sign.crypto-type=sm` or customize by implementing `CipherService`)
  - b. Authentication/authorization: implement `FrameworkAuthService` (defaults to Sa-Token)
  - c. Startup parameter loading: implement `FrameworkInitDataService`
  - d. Post-startup execution: implement `FrameworkInitRunService` (backed by `CommandLineRunner.run()`)
  - e. Multi-tenancy: no manual handling required here
  - f. User service: implement `FrameworkUserService`
  - g. Custom interceptor: implement `FrameworkInterceptorService`
- 7. Utilities:
  - a. Encryption/decryption utility
  - b. Data dictionary translation
  - c. Document download
  - d. i18n key definitions
  - e. i18n helper
  - f. API response messages
  - g. Browser / user-agent helper
  - h. Pagination conversion
  - i. Pagination utility
  - j. JavaBean handling in Web layer
  - k. Redis utility
  - l. Chinese cryptography (SM) utility
  - m. Spring utility
  - n. String utility
  - o. User utility
  - p. Parameter validation utility
  - q. Web utility
  - r. Zip utility
  - s. Excel import/export wrapper based on Apache Fesod, supporting CSV, XLSX, and XLS

###### ***job*** Scheduled Jobs
> Scheduled task framework
- 1. Enable `@EnableQuartzRegister`
- 2. Implement `JobLogBaseService` for job log recording
- 3. Usage: invoke `SchedulerManager`

###### ***license*** Project License
> License verification for projects

Private key algorithm: `-keyalg RSA -sigalg SHA256withRSA -keysize 2048`

Can verify server IP address, MAC address, CPU serial number, and motherboard serial number. On macOS, since CPUs do not expose a serial number, the hardware UUID is read instead.

Generate keystores using `keytool`:
```shell
# alias: key entry alias
# keystore: private keystore file name (generated in current directory)
# storepass: private keystore password
# keypass: alias entry password (should match storepass)
keytool -genkeypair -keyalg RSA -sigalg SHA256withRSA -keysize 2048 -validity 3650 -alias "alias" -keystore "privateKeys.keystore" -storepass "pwd" -keypass "pwd" -dname "CN=localhost.cn, OU=localhost, O=localhost, L=WH, ST=HB, C=CN"

# Export public certificate from private keystore in current directory
keytool -exportcert -alias "alias" -keystore "privateKeys.keystore" -storepass "pwd" -file "certfile.cer"

# Import certificate into public truststore (certfile.cer can be deleted afterwards)
# keystore: public truststore file name
# storepass: public truststore password
keytool -import -alias "alias" -file "certfile.cer" -keystore "publicCerts.keystore" -storepass "pwd"

# Inspect keystore details
keytool -list -keystore privateKeys.keystore -v
```

###### ***mini*** Mini-Program Login
> Mini-program login  
Implement `FrameworkMiniLoginService`.

###### ***oauth*** OAuth2 Third-Party Login
> Supports GitHub, Gitee, and WeChat; requires:
- 1. Configure `app.auth.github.clientSecret` and `app.auth.github.clientId`
- 2. Implement `FrameworkAuthProofService`
- 3. Extend other custom providers by implementing `AbstractThirdPartyAuthServiceImpl`

###### ***other*** Other Login Modes
> Requires implementing `FrameworkOtherLoginService`.

###### ***pwd*** Password Login
> Requires implementing `FrameworkUserLoginService`.

###### ***scan*** QR Code Login
> Requires implementing `FrameworkScanLoginService`.

###### ***monthly-table*** Monthly Table Creation & Writing
> Defaults to querying and writing to the table for the current month.  
To work with historical tables, use the `MonthlyTable` annotation together with `MonthlyTableHandler.select()` or `MonthlyTableHandler.setLast()` to switch tables, or switch manually in a `try-finally` block.

Configuration example:
```yaml
app:
  mt:
    enabled: true
    tables:
      - tm: t_device_report_log
        drop-time: -6
```

###### ***Modbus*** Modbus Data Acquisition
> Used for collecting data via the Modbus protocol.  
> Must implement `ModbusDataService` to initialize data collection metadata, following a four-tier hierarchy: Modbus -> Serial Port -> Slave Address -> Register.  
> Implement `DataHandlerService` to receive collected data.  
> Implement `SingleDataHandlerService` for scenarios where a slave address maps to a single device; pairing it with `@ModbusCalc` on bean fields enables automatic mapping.  
> Supports configuring polling frequency, whether scan configuration is needed, scan interval, and retry count. When multiple data handler implementations exist, specify them during data initialization.

Enable configuration:
```yaml
app:
  modbus:
    enabled: true
```

###### ***mq-vertx*** Vert.x Message Queue
> Implements a message queue using Vert.x. Inject `MqConsumer` and `VertxMqProducer` directly and call them.

###### ***mqtt-vertx*** Vert.x MQTT
> Implements MQTT using Vert.x with retry support.
- 1. Auto default implementation:
  - 1. Implement `MqttAutoBaseTopic` on an enum to define MQTT topic, MQ topic, and command decode mode, and specify the default topic as `DEFAULT_TOPIC`
  - 2. Implement `BaseTopicType` on an enum to specify the MQ topic
  - 3. Implement `InitializationMqttService`, inject MQTT configuration, and implement transcoding for the default topic
  - 4. Extend `AbstractEventStrategy` to handle decoded commands for the default topic
- 2. Consuming multiple topics:
  - 1. Configure MQTT and MQ topics
  - 2. Implement `SubscribeHandleBaseService` to consume MQTT topics
  - 3. Implement `HandMqttSubscribeConsumer` to consume new MQ subscription messages and process data
- 3. Sending messages: inject `MqttSendService` and call it directly
- 4. For retry support, use `SendWithRetry` and implement `SendRetryService`

###### ***opt-log*** Operation Log Recording
> Records API operation logs.  
> Enable with `@EnableOptLog`.  
> Enable detailed payload logging with:
```yaml
app:
  opt-log:
    data-log: true
```
Add JVM open flags to avoid reflection errors: `--add-opens java.base/sun.reflect.annotation=ALL-UNNAMED --add-opens java.base/java.lang.reflect=ALL-UNNAMED`

###### ***oss*** Object Storage Implementation
> Supports: Amazon S3, Alibaba Cloud OSS, Qiniu, MinIO, and local storage.  
> For local path uploads, implement `UploadBizService` and configure `fontUrl` (which can pair with preview annotations); `fontUrl` must start with `/api/anon`.  
> Supports large-file multipart upload and download.

###### ***excel*** Excel Processing
> Handles Excel import and export using `ExcelUtil`. Bean usage with dictionary translation and i18n support:
```java
    /** Primary key ID */
    @ExcelIgnore
    @Schema(description = "Primary key ID")
    private String id;
    
    /** Name */
    @ExcelProperty("Export.staff.name")
    @Schema(description = "Name")
    private String staffName;
    
    /** ID number */
    @Schema(description = "ID number")
    @ExcelProperty("Export.staff.id")
    private String idNumber;
    
    @Schema(description = "Tag info")
    @ExcelProperty("Export.staff.epc")
    private String epc;
    
    /** Staff type */
    @Schema(description = "Staff type")
    @DictTrans(type = DictType.STAFF_TYPE)
    @ExcelProperty(value = "Export.staff.type", converter = ExcelWriteConverter.class)
    private String staffType;
    
    /** Created time */
    @Schema(description = "Created time")
    @JsonFormat(pattern = DateUtil.YYYY_MM_DD_HH_MM_SS)
    @ExcelProperty("Export.staff.time")
    private LocalDateTime createdTime;
```

###### ***sa*** Sa-Token Authentication & Authorization
> Implements authentication and authorization using Sa-Token.  
> Isolates tokens from business data in Redis:
```yaml
  app:
    login:
      token-database: 12
```
> Auth interceptor configuration notes:
- 1. `auth-patterns`: auth interception path pattern, defaults to `/**`
- 2. `auth-exclude-path`: auth whitelist, defaults to `/api/anon/**`, Swagger routes, error routes, etc.
- 3. `wrapper-url`: HTTP request wrapper path pattern
- 4. `params-patterns`: request interception pattern
```yaml
  app:
    api-url:
      auth-patterns:
        - /**
      auth-exclude-path:
        - /oauth2/**
        - /api/anon/**
      params-patterns:
        - /api/**
      wrapper-url: /api/*
```
> Includes duplicate submission prevention.

###### ***tenant*** Multi-Tenancy
> Multi-tenant configuration:
- 1. Enable via configuration:
```yaml
app:
  tenant:
    enable: true
    expired-check: true
    tables: [sys_file_mapping]
```
- 2. Tenant expiration check: implement `BaseTenantLicenseService` to query tenant license/expiration info from the database.
- 3. Per-method ignore: annotate target methods on `Mapper` interfaces with `@InterceptorIgnore(tenantLine = BaseConstants.IGNORE)`.

###### ***SQL日志*** SQL Logging
> Uses `p6spy` to monitor SQL execution and supports slow-SQL logging.  
> Wrapped so it can be excluded from production builds when not needed.  
> Takes effect once added to the datasource configuration.

Default configuration:
```yaml
app:
  spy:
    enabled: true
    log-all: true
    slow-threshold: 300
```
Datasource connection:
```yaml
spring:
  datasource:
    driver-class-name: com.p6spy.engine.spy.P6SpyDriver
    url: jdbc:p6spy:mysql://127.0.0.1:3306/...
```

###### ***web*** Web Module
- 1. Provides core web capabilities: integrates MyBatis-Plus, i18n, Swagger, global exception handling, and automatic MyBatis-Plus population of ID, created time, created by, updated time, and updated by.
- 2. Wraps requests for signing and encryption.
- 3. Handles standard dictionary/reference data loading and login log recording.
- 4. Implements login and logout flows.
- 5. Additional notes:
  - A. Enable i18n:
  ```yaml
    app:
      login:
        i18n: true
  ```
  - B. Request signing and encryption:
    - Signing:
      > Signature logic:
      >
      > - `Whj-Nonce`: random nonce
      > - `Whj-Timestamp`: timestamp in seconds, default expiration 60s
      > - `Whj-Signature`: signature generated by sorting nonce, timestamp, and data JSON string lexicographically, concatenating them, and hashing with SHA-256.

      ```yaml
        app:
          sign:
            sign-enable: true
            # Expiration in seconds, default 60s
            sign-exp-time: 60
      ```
    - Encryption:
      ```yaml
        app:
          sign:
            crypto-enable: true
            # Encryption mode: rsaRse or Chinese SM (sm), default rsaRse
            crypto-type: rsaRse
            private-key: ******
            public-key: *******
          api-url:
            wrapper-enable: true
      ```
    - Bypass encryption on a single request by setting header `Whj-Encrypt = 'false'`.
    - Bypass encryption by wildcard path:
      ```yaml
        app:
          api-url:
            wrapper-exclude-url: [/api/non_encrypt/*]
      ```
  - C. Requires implementing `FrameworkInitDataService`.

###### ***ws-vertx*** Vert.x WebSocket
> Implements WebSocket using Vert.x.
- 1. Implement enum `WsBaseEnum`
- 2. Publish messages by injecting `WebsocketPublish` and calling it

###### ***Vmt*** Video Streaming Service
> Uses FFmpeg to push video streams to SRS or ZLMediaKit.  
> Reuses streams when multiple clients play the same device so each device has only one active push stream.  
> Manages connections via a local cache and automatically stops pushing when no clients are viewing to save resources.  
> Supports push stream authentication callbacks.

- 1. Implement `VmtBizService` (required) for parameter configuration and device details lookup
- 2. Trigger stream pushing via `StreamPushingService`
- 3. Handle push auth callbacks via `VmtCallbackService`

###### Global Exception Handling
- 1. All runtime exceptions are handled uniformly.
- 2. Throw `AppException("用户{}不存在！", userName)` for business exceptions, supporting both i18n keys and direct messages.

###### Internationalization (i18n) Configuration
- 1. Define business exception messages in `message.properties` with codes starting with `BIZ` followed by nine digits, organized by business module.
- 2. Define request validation messages in `validator.properties`, for example:
  ```properties
  Applet.Wrr.refundNo=退款订单不能为空！
  ```
  ```java
  /**
   * Refund order number
   */
  @NotBlank(message = "{Applet.Wrr.refundNo}")
  @Schema(description = "Refund order number")
  private String refundNo;
  ```

###### Login, Logout, Auth & User Context
- 1. Core login, logout, and authentication flows are built in; you only need to implement database interaction logic:
  - Call `UserLoginService` and implement the corresponding methods in `FrameworkUserLoginService`
  - For QR login, call `ScanLoginService` and implement `FrameworkScanLoginService`
  - Call the logout endpoint/service directly
  - Auth route rules and whitelists come with sensible defaults
- 2. No extra auth boilerplate needed in business code.
- 3. Access current user details via `UserUtil`, including in multi-threaded execution:
  - Child threads can use `UserUtil` directly when the parent thread is authenticated.
  - In non-web contexts, set user context explicitly before running logic on main or child threads:
  ```java
  UserContextHolder.setInfo(uid, token, tenantId);
  // doing work...
  UserContextHolder.clear();
  ```
- 4. Login and logout logs are recorded automatically.
- 5. Login settings under `app.login`:
  - `login-error`: whether to lock after failed password attempts (default `false`)
  - `error-count`: number of failed attempts before locking (default `5`)
  - `user-channel`: whether to lock per login channel (default `false`)
  - `exp-time`: lock duration in seconds, default `86400` (1 day)