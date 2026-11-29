# Applet Framework

基于 Java 与 Spring Boot 构建的模块化开发框架，面向企业级业务系统与物联网平台，提供从基础组件、通用业务能力到技术集成的完整支撑，帮助开发者减少重复建设，提升开发效率与项目可维护性。

框架覆盖 **Java 8、17、25** 及 **Spring Boot 2、3、4** 相关版本，围绕不同项目的技术栈与升级需求组织模块，兼顾既有项目维护与新项目开发。采用分层、模块化架构，将基础工具、通用功能、业务能力与底层技术实现解耦，通过独立的 Spring Boot Starter 按需引入功能，避免不必要的依赖耦合。

框架提供丰富的通用能力，涵盖登录认证与 OAuth2、第三方登录、请求参数加解密、接口限流、分布式锁、重复提交防护、国际化与时区处理、消息队列、MQTT、Modbus 数据采集、WebSocket、视频流推送、定时任务、多租户、操作日志与 SQL 日志，以及按月建表和数据写入等功能。同时集成 **OSS 文件存储、Excel/CSV 数据处理、Redis、Redisson、Jackson、MyBatis-Plus** 等常用技术组件，减少不同项目重复集成和维护基础设施的工作量。

框架注重 **可扩展性、技术解耦与实际项目复用**。通过统一服务接口封装鉴权、用户服务、请求加解密、初始化流程、消息生产与消费等核心能力，允许业务项目替换默认实现或接入自定义逻辑；同时统一基础配置、请求上下文、异常处理与通用工具，让各模块能够独立演进，并适应不同业务场景的组合需求。

无论是传统 Java 后端服务、企业业务系统，还是涉及设备接入、数据采集与实时通信的 IoT 平台，都可以根据项目需求选用相应模块，构建可复用、易扩展、便于长期维护的应用基础。

> **Language：** [English](./README.md)

### 技术栈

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

### 功能与协议

<p>
<img src="https://img.shields.io/badge/MQTT-IoT%20Messaging-660066?style=flat-square" alt="MQTT">
<img src="https://img.shields.io/badge/Modbus-Data%20Acquisition-00599C?style=flat-square" alt="Modbus">
<img src="https://img.shields.io/badge/WebSocket-Realtime-010101?style=flat-square" alt="WebSocket">
<img src="https://img.shields.io/badge/OAuth2-Authorization-3C873A?style=flat-square" alt="OAuth2">
<img src="https://img.shields.io/badge/OSS-Object%20Storage-orange?style=flat-square" alt="OSS">
<img src="https://img.shields.io/badge/Excel-Import%20%26%20Export-217346?style=flat-square" alt="Excel">
<img src="https://img.shields.io/badge/CSV-Data%20Processing-217346?style=flat-square" alt="CSV">
<img src="https://img.shields.io/badge/SM2%20%2F%20SM4-国密算法-C41E3A?style=flat-square" alt="SM2 and SM4">
<img src="https://img.shields.io/badge/AES%20%2B%20RSA-Data%20Encryption-00599C?style=flat-square" alt="AES and RSA">
</p>

### 框架能力

<p>
<img src="https://img.shields.io/badge/Spring%20Boot%20Starter-Modular-6DB33F?style=flat-square" alt="Spring Boot Starter">
<img src="https://img.shields.io/badge/Multi--Tenant-多租户-5C6BC0?style=flat-square" alt="Multi Tenant">
<img src="https://img.shields.io/badge/Distributed%20Lock-分布式锁-red?style=flat-square" alt="Distributed Lock">
<img src="https://img.shields.io/badge/Rate%20Limiting-接口限流-orange?style=flat-square" alt="Rate Limiting">
<img src="https://img.shields.io/badge/Internationalization-i18n-00897B?style=flat-square" alt="Internationalization">
<img src="https://img.shields.io/badge/Scheduled%20Tasks-定时任务-7952B3?style=flat-square" alt="Scheduled Tasks">
<img src="https://img.shields.io/badge/Operation%20Log-操作日志-607D8B?style=flat-square" alt="Operation Log">
<img src="https://img.shields.io/badge/SQL%20Log-SQL日志-607D8B?style=flat-square" alt="SQL Log">
<img src="https://img.shields.io/badge/Third--Party%20Login-第三方登录-1677FF?style=flat-square" alt="Third Party Login">
<img src="https://img.shields.io/badge/Video%20Streaming-视频流推送-7952B3?style=flat-square" alt="Video Streaming">
<img src="https://img.shields.io/badge/Monthly%20Table-按月建表-0288D1?style=flat-square" alt="Monthly Table">
</p>

### Maven 使用

通过 Maven 引入框架模块时，使用以下坐标：

- **GroupId**：`cn.sinozg.applet`
- **ArtifactId**：需要引入的模块名称
- **Version**：对应模块的发布版本

在项目的 `pom.xml` 中添加依赖：

```xml
<dependency>
    <groupId>cn.sinozg.applet</groupId>
    <artifactId>模块名称</artifactId>
    <version>版本号</version>
</dependency>
```

可以点击下方链接，查看 Applet Framework 在 MvnRepository 上的模块及版本信息：

[![MvnRepository](https://img.shields.io/badge/MvnRepository-applet-blue?style=flat-square)](https://mvnrepository.com/artifact/cn.sinozg.applet)


#### 通用核心代码
##### 实现功能点：

- 1、登录（账号密码、小程序登录注册 、其他模式登录）、用户token、用户信息缓存；
- 2、登录日志，操作日志记录；
- 3、防重复提交、图片地址转化、标准数据转化、操作日志；
  - 图片地址转化 使用注解`@PicUrl` 配置访问前缀`app.font-url`
  - 防重复提交`@RepeatSubmit`
  - 标准数据转义`DictUtil`，出参属性使用注解 如：`@DictTrans(type = DictType.GENDER)`
  - 日志操作`@OptLog`

- 4、框架基本配置：Redis、Redisson、MyBatis-Plus、Jackson、Swagger；
- 5、全局异常；
- 6、小程序支付相关：支付、支付回调、退款、退款回调 `PaymentService` 需要实现`FrameworkPayService`；
- 7、账号登录需要实现`FrameworkUserLoginService`；
- 8、腾讯服务器对接和操作日志记录需要实现`FrameworkService`
- 9、基本工具类。


##### 项目整体结构
使用命令行 `tree  >> F:\down\tree.txt` 输出  
mac `tree -L 2`
```json
├─applet-base 基类
├─applet-fun 工具相关
│  ├─applet-annotation 注解
│  ├─applet-spring spring相关
│  ├─applet-instruct 指令编码解码
│  ├─applet-login-base 登录相关基础
│  ├─applet-mq 消息队列基础
│  ├─applet-tencent 腾讯相关
│  └─applet-tool 自定义工具类
└─applet-starter 其他插件
    ├─applet-job-boot-starter 任务
    ├─applet-license-client-boot-starter 项目授权许可
    ├─applet-login-mini-boot-starter 小程序登录
    ├─applet-login-oauth-boot-starter oauth2授权
    ├─applet-login-other-boot-starter 其他登录（苹果、谷歌、FB、Github、Gitee、微信）
    ├─applet-login-pwd-boot-starter 密码模式登录
    ├─applet-login-scan-boot-starter 扫码登录
    ├─applet-monthly-table-boot-starter 按月创建表 写表
    ├─applet-modbus-boot-starter modbus 数据采集
    ├─applet-mq-vertx-boot-starter Vert.x实现消息队列
    ├─applet-mqtt-vertx-boot-starter Vert.x实现MQTT
    ├─applet-opt-log-boot-starter 操作日志记录
    ├─applet-oss-boot-starter 文件存储实现
    ├─applet-poi-boot-starter excel处理
    ├─applet-sa-boot-starter sa登录授权
    ├─applet-sql-log-boot-starter  SQL日志打印
    ├─applet-tenant-boot-starter 租户
    ├─applet-vmt-boot-starter 视频流推送
    ├─applet-web-boot-starter Web 服务
    └─applet-ws-vertx-boot-starter Vert.x实现websocket
```

##### 各模块介绍及使用
###### ***base*** 基础模块
>包含：工具类、常量、全局异常
- 1、工具类：排列组合、数字计算、密码强度、日期操作、文件操作、Http请求、身份证、Json、对象（Pojo）操作、线程、雪花算法、自用工具类
- 2、常量：基础常量、Redis Key、自定义Header、Jackson对象
###### ***annotation*** 注解
>包含：
- 1、标准数据转义
- 2、国际化，返回的数据需要国际化的字段
- 3、Json字段，可以自动将数据库的json字段自动装配
- 4、图片显示地址
- 5、接口限流
- 6、分布式锁
- 7、自定义正则表达式验证
- 8、接口表单重复提交
- 9、国际化时区，入参
- 10、国际化时区，出参

###### ***instruct*** 指令编码解码
>使用注解的方式将指令进行编码和解码。

###### ***login-base*** 登录基础

###### ***mq*** 消息队列
>消息对象抽象

需要实现接口`MqConsumer` 和 `MqProducer`

###### ***Tencent*** 腾讯相关
>微信支付、微信服务器验证

###### ***spring*** spring相关的框架
- 1、配置了Jackson、Redis、Redisson、Http的SSL请求证书，
- 2、系统自定义配置参数读取
- 3、接口参数基类定义、框架底层参数定义
- 4、用户、语言、链路等线程信息
- 5、动态定时任务基类
- 6、基本服务实现
  - a、请求参数加解密的实现 国密或者AES+RSA，默认为AES+RSA，使用国密可以通过配置 `app.sign.crypto-type=sm` 修改，或者通过实现接口`CipherService` 自定义
  - b、鉴权，实现接口`FrameworkAuthService`，默认为Sa-Token
  - c、启动参数加载，实现接口`FrameworkInitDataService`
  - d、启动后执行的类，实现接口`FrameworkInitRunService`，实际上是`CommandLineRunner.run()`
  - e、租户 不需要处理
  - f、用户服务，实现`FrameworkUserService`
  - g、自定义拦截器，实现接口 `FrameworkInterceptorService`即可
- 7、工具类
  - a、加解密工具
  - b、数据字典翻译
  - c、下载文档
  - d、国际化名称定义
  - e、国际化名称
  - f、接口消息
  - g、浏览器、操作
  - h、分页转换
  - i、分页工具类
  - j、JavaBean Web里的处理
  - k、Redis
  - l、国密
  - m、Spring工具类
  - n、字符串
  - o、用户
  - p、参数校验
  - q、Web
  - r、Zip
  - s、Excel导入导出封装，基于Apache Fesod实现，兼容Csv、Xlsx、Xls

###### ***job*** 定时调度
>定时调度框架
- 1、启用`@EnableQuartzRegister`
- 2、实现接口`JobLogBaseService`，日志记录接口
- 3、调用方式：调用类`SchedulerManager`

###### ***license*** 项目授权许可证
>对项目进行授权许可证

私钥类型为 `-keyalg RSA -sigalg SHA256withRSA -keysize 2048`

可以验证服务器的ip地址、mac地址、cpu序列号、主板序列号。MacOS下，cpu没有序列号，读取的是硬件的uuid。

使用keytool生成公私钥证书库
```shell
# alias 别名
# keystore 私钥库文件名称（生成在当前目录）
# storepass 私钥库密码（获取 keystore 信息所需的密码，密钥库口令）
# keypass 别名条目的密码(密钥口令) 需要和storepass 一致
keytool -genkeypair -keyalg RSA -sigalg SHA256withRSA -keysize 2048 -validity 3650 -alias "alias" -keystore "privateKeys.keystore" -storepass "pwd" -keypass "pwd" -dname "CN=localhost.cn, OU=localhost, O=localhost, L=WH, ST=HB, C=CN"

# 把私钥库内的公钥导出到一个文件当中 在当前目录下执行
keytool -exportcert -alias "alias" -keystore "privateKeys.keystore" -storepass "pwd" -file "certfile.cer"

# 再把这个证书文件导入到公钥库，certfile.cer 没用了可以删掉了
# keystore 公钥文件名称
# storepass 公钥库密码
keytool -import -alias "alias" -file "certfile.cer" -keystore "publicCerts.keystore" -storepass "pwd"

# 查看密钥信息
keytool -list -keystore privateKeys.keystore -v
```


###### ***mini*** 小程序登录
> 小程序登录  
实现接口`FrameworkMiniLoginService`

###### ***oauth*** 需要授权登录的
> 实现了Github、Gitee、Wechat，需要
- 1、配置 `app.auth.github.clientSecret` 和 `app.auth.github.clientId`
- 2、需要实现接口`FrameworkAuthProofService`
- 3、扩展其他自定义的方式，实现接口`AbstractThirdPartyAuthServiceImpl`

###### ***other*** 其他登录
> 需要实现接口`FrameworkOtherLoginService`

###### ***pwd*** 密码模式登录
> 需要实现接口`FrameworkUserLoginService`

###### ***scan*** 扫码登录
> 需要实现接口`FrameworkScanLoginService`

###### ***monthly-table*** 按月创建表、写表
> 默认查询、写入当前月对于的表  
如果要处理历史表使用注解 `MonthlyTable` 配合`MonthlyTableHandler.select()` 或者 `MonthlyTableHandler.setLast()` 切换表   
也可以自己通过try-finally 手动切换

配置如下：
```yaml
app:
  mt:
    enabled: true
    tables:
      - tm: t_device_report_log
        drop-time: -6
```

###### ***Modbus*** Modbus 数据采集功能
> 用于采用Modbus协议采集数据  
> 必须实现接口`ModbusDataService`，用于数据采集信息的初始化。采用四层结构Modbus-->串口-->从机地址-->寄存器  
> 实现接口`DataHandlerService`用于接收采集到的数据  
> 实现接口`SingleDataHandlerService`用于处理一个丛机地址里面都是一台设备的场景。配合注解 `ModbusCalc` 在bean里面使用，可以实现自动映射  
> 可以设置采集频次、是否需要扫描配置、扫描间隔、重试次数。多个数据处理实现类的，可以在获取初始化数据的时候配置


启用配置如下：
```yaml
app:
  modbus:
    enabled: true
```

###### ***mq-vertx*** Vert.x实现消息队列
> 使用Vert.x实现消息队列，直接注入`MqConsumer`和`VertxMqProducer`，然后调用即可

###### ***mqtt-vertx*** Vert.x实现MQTT
> 使用Vert.x实现MQTT，可以重试
- 1、自动默认实现
  - 1、枚举值实现`MqttAutoBaseTopic`接口，用于定义MQTT的topic、MQ的topic、指令解码模式，且必须指定默认topic，设置为`DEFAULT_TOPIC`
  - 2、枚举值实现`BaseTopicType`接口，指定MQ的topic
  - 3、实现接口`InitializationMqttService`，注入MQTT的配置，实现默认`topic`的转码
  - 4、继承接口`AbstractEventStrategy`，实现默认`topic`的指令数据处理
- 2、消费多个topic
  - 1、配置MQTT和MQ的topic
  - 2、实现`SubscribeHandleBaseService`，消费MQTT的topic
  - 3、实现`HandMqttSubscribeConsumer`，消费MQ的订阅新消息，处理数据
- 3、发送消息，直接注入`MqttSendService` 然后调用即可
- 4、如果需要使用重试机制，可以使用`SendWithRetry`,并且实现接口`SendRetryService`


###### ***opt-log*** 记录操作日志
> 记录接口日志操作记录
> 开启日志，使用注解`@EnableOptLog`
> 开启详情记录配置如下：
```yaml
app:
  opt-log:
    data-log: true

```
需要加配置，防止发射错误`--add-opens java.base/sun.reflect.annotation=ALL-UNNAMED --add-opens java.base/java.lang.reflect=ALL-UNNAMED`


##### ***oss*** 文件存储实现
> 支持：亚马逊S3、阿里云OSS、七牛、MinIO、本地存储
> 本地路径上传，需要实现接口 `UploadBizService`，配置fontUrl，可配合注解Pic实现预览，fontUrl必须是`/api/anon`开始
> 支持大文件分片上传和下载


###### ***excel***处理
> 处理excel导入导出  
> 使用`ExcelUtil`。bean的使用方式，支持数据字典翻译、国际化，如下：
```java
    /** 主键id */
    @ExcelIgnore
    @Schema(description = "主键id")
    private String id;
    
    /** 名称 */
    @ExcelProperty("Export.staff.name")
    @Schema(description = "名称")
    private String staffName;
    
    /** 证件号码 */
    @Schema(description = "证件号码")
    @ExcelProperty("Export.staff.id")
    private String idNumber;
    
    @Schema(description = "标签信息")
    @ExcelProperty("Export.staff.epc")
    private String epc;
    
    /** 人员类型 */
    @Schema(description = "人员类型")
    @DictTrans(type = DictType.STAFF_TYPE)
    @ExcelProperty(value = "Export.staff.type", converter = ExcelWriteConverter.class)
    private String staffType;
    
    /** 创建时间 */
    @Schema(description = "创建时间")
    @JsonFormat(pattern = DateUtil.YYYY_MM_DD_HH_MM_SS)
    @ExcelProperty("Export.staff.time")
    private LocalDateTime createdTime;
```

###### ***sa*** sa登录授权
> 使用Sa-Token，实现鉴权  
> 实现token与业务数据在Redis的隔离
```yaml
  app:
    login:
      token-database: 12
```
> 鉴权拦截器，配置说明
- 1、auth-patterns 授权拦截 默认`/**`
- 2、auth-exclude-path 鉴权白名单 默认为`/api/anon/**`、 Swagger相关的 error等
- 3、wrapper-url http请求包装
- 4、params-patterns 请求拦截所有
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
> 防重复提交

###### ***tenant*** 租户
>多租户配置
- 1、开启配置如下：
```yaml
app:
  tenant:
    enable: true
    expired-check: true
    tables: [sys_file_mapping]
```
- 2、租户有效期设置，实现类`BaseTenantLicenseService`，从db里面查询到租户的配置信息。
- 3、单个方法需要忽略的配置使用注解在对应mapping.java 的方法上加上注解 `@InterceptorIgnore(tenantLine = BaseConstants.IGNORE)`


###### ***SQL日志*** SQL日志
> 使用`p6spy`实现对SQL日志运行监控，可以配置超时日志  
> 封装主要是为了实现生产环境下不将包打进去  
> 只需在SQL的配置上加入即可生效

配置如下（默认值）：
```yaml
app:
  spy:
    enabled: true
    log-all: true
    slow-threshold: 300
```
SQL连接
```yaml
spring:
  datasource:
    driver-class-name: com.p6spy.engine.spy.P6SpyDriver
    url: jdbc:p6spy:mysql://127.0.0.1:3306/...
```

###### ***web*** web
- 1、实现基本的web功能，集成MyBatis-Plus，国际化、swagger、全局异常，MyBatis-Plus主键、创建日期、创建人、修改日期、修改人的自动写值。
- 2、请求的包装，请求参数加签、加密
- 3、标准数据加载、登录日志写入
- 4、登录、登出实现
- 5、其他说明
  - A、国际化开启
  ```yaml
    app:
      login:
        i18n: true
  ```
  - B、请求参数加签、加密
    - 加签

      > 签名逻辑：
      >
      > - Whj-Nonce：随机数
      > - Whj-Timestamp：时间戳，秒，过期时间默认60秒
      > - Whj-Signature：加签数据。随机数、时间戳、数据的json字符串三项按照字符排序后，拼接成的字符串，然后在使用sha256加签得到的字符串。

      ```yaml
        app:
          sign:
            sign-enable: true
            # 过期时间 默认60S
            sign-exp-time: 60
            
      ```

    - 加密
      ```yaml
        app:
          sign:
            crypto-enable: true
            # 加密模式 rsaRse或者国密sm 默认rsaRse
            crypto-type: rsaRse
            private-key: ******
            public-key: *******
          api-url:
            wrapper-enable: true
      ```

    - 单独接口免加密，请求设置头 `Whj-Encrypt = 'false'`

    - 接口通配免加密
      ```yaml
        app:
          api-url:
            wrapper-exclude-url: [/api/non_encrypt/*]
      ```
  - C、需要实现接口`FrameworkInitDataService`

###### ***ws-vertx*** Vert.x实现websocket
>用Vert.x实现websocket
- 1、实现枚举值`WsBaseEnum`
- 2、发布消息，注入`WebsocketPublish`，调用即可

###### ***Vmt*** 流媒体服务
>Ffpmeg实现推送视频流到SRS或者ZLMediaKit  
>实现客户端对同一设备播放时候的重复利用，保证一台设备只有一个推流服务  
>实现通过本地缓存对链接的管理，没有客户端播放的时候，自动终止推流，避免资源浪费  
>支持推流鉴权回调

- 1、参数配置实现和设备具体信息获取，实现接口`VmtBizService`，必须
- 2、调用推流`StreamPushingService`，调用接口即可
- 3、推流鉴权回调`VmtCallbackService`

###### 全局异常处理
- 1、所有运行异常均已经处理；
- 2、业务异常使用自定义异常`AppException("用户{}不存在！", userName)`，支持国际化和非国际化（消息直接使用中文）
###### 国际化配置
- 1、业务异常，定义在message.properties，code以BIZ开头后面九位，依据业务模块划分
- 2、入参参数校验 定义在validator.properties 使用方式：
  ```java
    Applet.Wrr.refundNo=退款订单不能为空！
  
    /**
     * 退款订单
     */
    @NotBlank(message = "{Applet.Wrr.refundNo}")
    @Schema(description = "退款订单")
    private String refundNo;
  ...
  ```

###### 登录、登出鉴权 用户信息
- 1、登录登出鉴权基本功能实现，需要实现与数据库交互的逻辑即可
  - 直接调用方法`UserLoginService`， 需要实现`FrameworkUserLoginService`里面对应的方法
  - 扫码登录调用`ScanLoginService`， 需要实现`FrameworkScanLoginService`里面的方法
  - 登出直接调用接口
  - 鉴权路由配置和白名单已设置默认值
- 2、鉴权逻辑不需要再处理
- 3、用户信息使用`UserUtil`，可以直接获取到登录用户的具体信息，包含在多线程模式下
  - 线程模式下 在子线程中可以直接使用 UserUtil 工具类获取用户信息，前提是主线程必须是鉴权的
  - 在非web环境下 需要提前设置 用户信息，才可以在主线程和子线程下使用获取到用户信息
  ```java
  UserContextHolder.setInfo(uid, token, tenantId);
  // doing
   ........
  // end
  UserContextHolder.clear();
   ```
- 4、登录登出日志记录
- 5、登录相关配置 `app.login`
  - login-error 是否开启锁定密码错误 默认false
  - error-count 错误几次锁定 默认5次
  - user-channel 是否分登录渠道锁定 默认false
  - exp-time 锁定时间，默认86400（1天）