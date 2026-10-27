# 变更日志
## V4.0.0 · 2027-01-01
### 新增


### 修改
- 升级版本
  - Spring Boot 3.5.16->4.1.2
  - SpringDoc 2.9.1->3.0.0
  - Commons Lang3 3.20.0->3.21.0
  - Collections4 4.5.0->4.6.0
  - Commons Codec 1.22.1->1.23.0
  - MyBatis-Plus 3.5.17->3.5.17
  - Redisson 3.52.0->4.8.0
  - Tika 3.3.2->4.1.0
  - Bouncy Castle Provider 1.85.2->1.86
  - Vert.x 4.5.32->5.2.2
  - Fesod 2.0.2-incubating->2.1.0-incubating
  - POI 5.5.1->6.0.0
  - OkHttp 5.5.0->5.5.1
  - AWS SDK 2.54.9->2.55.12
  - Ali OSS V2 0.6.0->0.6.1
- 插件升级
  - Deploy 3.1.4->3.2.0
  - Surefire 3.5.6->3.6.0
  - Install 3.1.4->3.2.0
  - Compiler 3.15.0->3.16.0

- 修改MQTT，改为全由配置的方式，简化启动方式
- 修改Jackson配置，适配sp4
- 升级Tika，改为适配
- MQTT 证书
- S3 代理由HttpClient4 切换到HttpClient5
- 修改数据库Json字段自动填充类型的实现，移除对注解反射的依赖

### 修复

### 删除
- 排除OSS，Ali OSS里面对HttpClient4的依赖
- 删除`PojoUtil.setAnnotationValue` 避免不必要的反射`sun.reflect.annotation`出现



## V3.3.1 · 2026-10-26
### 修复
- 对多数据库达梦、Oracle的支持
- 操作日志报错无法获取Session的问题

## V3.3.0 · 2026-09-22

### 修改
- 升级版本
  - Sa-Token 1.45.0->1.46.0
  - OkHttp 5.4.0->5.5.0
  - AWS SDK 2.51.3->2.54.9
  - Ali OSS V2 0.5.1->0.6.0
  - SpringDoc 2.9.0->2.9.1
- 推流里面接口分层，初始化、清理、重启方法不再暴露给用户
- 优化文件格式的判断：懒加载、使用原生的方法增强兼容性
- 优化cpu主板获取方式
- 将浏览器解析器加载由项目启动阶段放在启动后
- 统一鉴权相关的Redis存储前缀
  - 分离Sa-Token里面token-name和存储前缀的概念
  - 统一鉴权、第三方鉴权、鉴权用户信息Redis存储的前缀
- 常量、工具类等增加`final`修饰
- `ThreadFun` 由core包下移动到util下
- 移动外部不使用的包，然后使用去掉`public`修饰
- 整理系统规整启动参数
  - 1、Jackson、HTTP请求证书、本地系统参数配置、参数校验自动注入到本地的静态工具类中
  - 2、其他启动参数`PostConstruct`
  - 3、启动后异步实现：数据库缓存加载到Redis、浏览器解析加载
- 修改名称：`SystemConfig`-->`SystemInitializer` `InitDataRunner`-->`SystemInitializerRunner`
- 增加分页请求参数的大小校验
- 适配Oracle12c+、达梦、MySQL8+，其他数据库也支持，只是标准数据分页需要自己实现

### 修复
- Sonar 代码检查
  - 1、修复臭味
  - 2、分离Bean的初始化和静态常量
  - 3、将系统配置提出来，作为工具类`ConfigUil`
  - 4、新增包装异常类`WrappException`
  - 5、Swagger 鉴权配置错误
- 

### 删除
- 1、删除`CavException` 替换为`AppException`
- 2、删除`PicService` 替换为`DefaultBizExtensionService`
- 3、删除`UploadLocalMappingService` 替换为`UploadBizService`
- 4、删除方法`StringUtil.randomBizCode`替换为`StringUtil.nextBizCode`
- 5、删除方法`FileStoreService.fileExtension`
- 6、删除属性`FileUploadParams.keyPrefix` 替换为函数`FileUploadParams.keyPrefixGenerator`


## V3.2.15 · 2026-08-12
### 新增
- Oss 通过预签名方式实现分片上传
- 法语国际化
- 流媒体推流服务

### 修改
- 升级版本
  - SpringDoc 2.8.17->2.9.0
  - MyBatis-Plus 3.5.16->3.5.17
  - Vert.x 4.5.28->4.5.32
  - AWS SDK 2.46.7->2.51.3
  - Commons Codec 1.22.0->1.22.1
  - MinIO 8.6.0->9.0.3
  - Ali OSS V2 3.18.5(V1)->0.5.1(V2)
  - Bouncy Castle Provider 1.84->1.85.2
  - Tika 3.3.1->3.3.2
- 插件升级
  - Sonatype 0.10.0->0.11.0
  - Surefire 3.5.5->3.5.6
  - Jar 3.5.0->3.5.1
  - Flatten 1.7.3->1.8.0
- 命名规范，将TIRSCI 修改为Applet
  - 国际化文件
  - 国际化的参数考研的key
  - TirsciUtil -> AppletUtil
- 命名规范，将CavException 替换为AppException
- HTTP 请求工具增加方法，优化多余的方法

### 修复
- 补全框架中遗留的未国际级的编码
- 图片地址还在使用旧的接口的问题

## V3.2.14 · 2026-06-26
### 新增
- 新增字符串获取浏览器Agent的方法
- 增加接口限制，忽略参数
- 文件大小转化的方法

### 修改
- 升级版本
  - Spring Boot 3.5.15->3.5.16
- 实现底层的扩展接口，图片转换、ip地址获取，用户可以自定义
- swagger 可配制化
- 修改按月删除表的逻辑

### 删除
- 1、删除拦截器打印日志

## V3.2.13 · 2026-06-12
### 新增
- RedisUtil 新增 limitKeys 方法

### 修改
- 升级版本
  - Spring Boot 3.5.14->3.5.15
  - Commons Codec 1.21.0->1.22.0
  - SpringDoc 2.8.16->2.8.17
  - Commons IO 2.21.0->2.22.0
  - Bouncy Castle Provider 1.82->1.84
  - Vert.x 4.5.26->4.5.28
  - AWS SDK 2.39.6->2.46.7
  - OkHttp 5.3.2->5.4.0
  - Tika 3.3.0->3.3.1
  - Fesod 2.0.1-incubating->2.0.2-incubating
- Jackson 适配3+
- 去掉所有的Lombok 避免底层导致IDEA报错的问题

### 修复
- 本地文件的javadoc注释，JavaBean get set方法的注释
- 未配置JVM反射时候，报错，直接退出应用程序

### 删除
- 1、去掉 `ExcelUtil.exportFile`
- 2、登陆授权失败后，将颁发的Token置空
- 3、删掉重复的方法 `DateUtil.toLdt(long milli)`


## V3.2.12 · 2026-04-24
### 新增
- 数据字典增加样式返回，支持前端的Tag

### 修改
- 升级版本
  - Spring Boot 3.5.12->3.5.14
  - Vert.x 4.5.25->4.5.26
  - Sa-Token 1.44.0->1.45.0
  - Tika 3.2.3->3.3.0
  - Bouncy Castle Provider 1.82->1.84
- Jackson 在序列号类型的时候做安全限制
- EasyExcel 改为Fesod

## V3.2.11 · 2026-04-08

### 修改 
- 升级版本
- 文件上传增加参数注解`@RequestParam`

## V3.2.10 · 2026-03-25
### 新增
- 新增BigDecimal 的数学运算

### 修改
- 升级版本
  - Spring Boot 3.5.11->3.5.12
  - Commons Codec 1.20.0->1.21.0
  - SpringDoc 2.8.15->2.8.16
  - Sa-Token 1.44.0->1.45.0
  - AWS SDK 2.39.2->2.39.6
  - Ali OSS 3.18.3->3.18.5
- 增加Excel导入表头校验、多行表头设置
- 增加 Csv导入，兼容UTF-8和GBK
- 导出增加表头前插入，增加默认的方式
- Excel 模板导出增加参数
- Excel 导入的时候数据转化异常的时候处理

### 修复
- 在Excel导入的时候，apply的时候重复执行

### 删除
- 1、Modbus级别的延迟时间，改为更小粒度的从机
- 2、MQTT发送时候返回的问题，框架是异步的，返回值是无效的
- 3、定时基类，子类类型传入的问题，多余参数
- 4、文件流转为 MultipartFile 的方法
- 5、微信小程序注册用户的方法

## V3.2.9 · 2026-02-20

#### 发布失败

### 修改
- 升级版本
  - Spring Boot 3.5.10->3.5.11
  - JetBrains 26.0.2-1->26.1.0
  - Commons Codec 1.20.0->1.21.0
  - SpringDoc 2.8.14->2.8.15
  - Vert.x 4.5.15->4.5.25


## V3.2.8 · 2026-01-22
### 新增
- 增加API请求入参和出参规范强制校验

### 修改
- 升级版本
  - Spring Boot 3.5.9->3.5.10
  - MyBatis-Plus 3.5.15->3.5.16
  - MinIO 8.5.17->8.6.0
  - Bouncy Castle Provider 1.82->1.83
  - POI 5.5.0->5.5.1
- 将Modbus 重新加载的方法暴露出来
- 证书授权改为直接写死代码，不从配置获取，防止篡改

### 修复
- 证书IP和Mac地址混淆的问题
- 从机地址为空的bug


## V3.2.7 · 2025-12-22

### 修改
- 升级版本
  - Spring Boot 3.5.8->3.5.9
  - OkHttp 5.2.3->5.3.2
  - Commons Text 1.14.0->1.15.0
  - Commons Lang3 3.19.0->3.20.0
  - MyBatis-Plus 3.5.14->3.5.15
  - plugin 相关升级

- Modbus相关
  - 采集频次下沉到串口级别，增加串口级别的循环配置
  - 如果不配置串口信息，就不启动定时读取数据
  - 增加写入Modbus的功能

### 修复
- MQTT 断开后重连，没有实现重现订阅的问题
- 苹果授权，判断校验开关的bug

### 删除
- MQTT 发送消息返回，无法正确返回，后续方法不再返回


## V3.2.6 · 2025-11-22
### 新增
- Modbus 增加工具类
- 日志数据分离时候，增加EL表达式切换表
- MQTT 增加配置参数 maxMessageSize
- 实现第三方授权自动绑定 email
- 实现苹果Token登陆的时候，校验参数

### 修改
- 升级版本
  - Spring Boot 3.5.7->3.5.8
  - Commons Codec 1.19.0->1.20.0
  - SpringDoc 2.8.13->2.8.14
  - OkHttp 5.2.1->5.2.3
  - Commons IO 2.20.0->2.21.0
  - POI 5.4.1->5.5.0
  - AWS SDK 2.32.11->2.39.2

### 修复
- 授权登陆时候，key为字符串的bug，判空
- 授权登陆的时候，增加一个回调的类型
- Modbus 采集改为4层结构，可以通过串口实现并行采集


## V3.2.5 · 2025-10-22
### 新增
- 新增Modbus 采集模块

### 修改
- 升级版本
  - Spring Boot 3.5.6->3.5.7
  - Commons Lang3 3.18.0->3.19.0
  - Redisson 3.51.0->3.52.0
  - OkHttp 5.1.0->5.2.1
  - AWS SDK 2.32.9->2.32.11
- 修改框架内的默认实现接口名称

### 修复
- MQTT 断开后自动连接

## V3.2.4 · 2025-09-22
### 新增
- 新增对于IoT日志量大，按月写表的功能`monthly-table`

### 修改
- 升级版本
  - Spring Boot 3.5.5->3.5.6
  - Redisson 3.50.0->3.51.0
  - SpringDoc 2.8.9->2.8.13
  - MyBatis-Plus 3.5.12->3.5.14
  - Tika 3.2.2->3.2.3
  - Bouncy Castle Provider 1.81->1.82
  - JetBrains 26.0.2->26.0.2-1

## V3.2.3 · 2025-08-22
### 新增
- 新增格式化数字注解`ScaleFormat`
- 新增根据字段值，判断是否必填的注解`ConditionalRequired` `ConditionalField`

### 修改
- 升级版本
  - Spring Boot 3.5.4->3.5.5
  - Commons Codec 1.18.0->1.19.0
  - Commons Lang3 3.17.0->3.18.0
  - Tika 3.2.1->3.2.2
  - SpringDoc 2.8.9->2.8.10
  - OkHttp 4.12.0->5.1.0
  - Commons Text 1.13.1->1.14.0
  - AWS SDK 2.32.4->2.32.26
- 支持Spring自带的validator手动验证javaBean参数
- 增加opsForHash 方法
- 增大Http请求时间 `READ_TIMEOUT`由10秒改为30秒
- 降低MQTT消息发送时候的日志基本

### 修复
- UTC 时区的问题
- Amazon 客户端为null的情况
- 获取`HttpServletRequest` 可能NPE的问题
- 完善spring环境下，国际化配置没有`en`文件的问题

## V3.2.2 · 2025-07-24
### 新增
- 新增SQL日志打印插件
- 新增OSS文件存储插件
- 新增国际化语言`俄语`
- 新增应用发布版本号接口

### 修改
- 升级版本
  - Spring Boot 3.5.3->3.5.4
  - Commons Lang3 3.17.0->3.18.0
  - Sa-Token 1.43.0->1.44.0
  - Commons IO 2.19.0->2.20.0
  - Tika 3.2.0->3.2.1
- 整理优化`MsgUtil`工具类
- Excel导出，增加可以过滤无效数据的条件
- 第三方授权登陆，增加传入`Token`的方式
- 新增Sa-Token 权限相关存储与业务隔离开关
- 数据字典，增加字段可以映射第三方的值`ThirdMapping`
- Swagger，可以配置化
- 增加注解`NotBlankOrEmpty`，判断数据是否为空
- 替换掉Lang3里面过时的方法

### 修复
- 序列化相关自定义注解，异常导致输出两个半段Json的问题
- 国际化，默认增加回滚语言中文
- 树形结构，没有根节点的时候NPE


