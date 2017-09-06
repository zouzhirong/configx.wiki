# 目录
* [快速开始](#使用方法)
* [简单属性配置](#)
* [复杂文件配置（XML/JSON等）](#)
* [国际化消息配置](#)
* [多版本配置并发控制](#)


# # 客户端使用
### 使用方法
1. 添加Maven依赖
```
<dependency>
    <groupId>com.configx</groupId>
    <artifactId>configx-client</artifactId>
    <version>1.0.0</version>
</dependency>
```

2. 在classpath下添加configx.properties文件
```
configx.client.config.app=应用ID，必填
configx.client.config.env=应用环境名称，必填
configx.client.config.profiles=Profile列表，多个之间用逗号分隔，如果多个Profile存在相同的配置，则越靠前的Profile优先级越高，选填，如果为空，则只获取默认Profile下的配置
configx.client.config.uri=配置管理系统提供的API URL：http://配置管理系统host/v1/config/
```

3. 使用@EnableConfigService注解开启配置管理服务。

### 使用教程
1. 使用@Value注入配置管理系统中的属性
```
@EnableConfigService
public class Application {

}

@Service
public class ValueDemoService {

    @Value("database.url")
    private String databaseUrl;

    @Value("database.max-active")
    private int databaseMaxActive;

    @Value("date")
    private String date;

    @Value("time")
    private String time;

    @Value("datetime")
    private String datetime;
}
```

2. 映射配置文件到Bean   
需要通过继承ConfigConverterSupport类来自定义转换器。    
我这里使用的是[simple-xml](http://simple.sourceforge.net/)框架将xml映射成Bean。
```
public class Student {
    @Attribute
    private String id;

    @Attribute
    private String name;
}

/**
 * students.xml文件对应的类型
 */
@ConfigBean("students.xml")
@VersionRefreshScope
public class Students {
    @ElementList(inline = true, entry = "student")
    private List<Student> students;
}

/**
 * 自定义配置转换器，将XML文件转换成Bean
 */
public class XmlConfigConverter extends ConfigConverterSupport {

    private static final Logger LOGGER = LoggerFactory.getLogger(XmlConfigConverter.class);

    @Override
    protected boolean matches(ConfigBean annotation, TypeDescriptor sourceType, TypeDescriptor targetType) {
        return annotation.value().endsWith(".xml");
    }

    @Override
    protected Object convert(String source, Class<?> targetClass) {
        Serializer serializer = new Persister(new AnnotationStrategy());
        try {
            return serializer.read(targetClass, source, false);
        } catch (Exception e) {
            LOGGER.error("Convert xml to " + targetClass + " error", e);
        }
        return null;
    }

}

/**
 * 使用配置管理系统来管理文件，自动将文件映射并注册为Spring Bean
 */
@EnableConfigService(converters = {XmlConfigConverter.class})
@Service
public class ConfigBeanExample implements InitializingBean {

    @Autowired
    private Students students;

    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("students: \n" + JSON.toJSONString(students.getStudents(), true));
    }
}

```

3. 集成Spring国际化消息    

只需要一个注解@EnableMessageSource，就可以无缝将Spring国际化消息迁移到配置管理系统中管理。

首先，在配置管理系统中，创建一个配置spring.messages.basename，内容为messages。
然后，创建一个messages.xml文件，将项目本地中的messages.xml内容复制到配置管理系统的messages.xml文件中。
![国际化消息配置](https://github.com/zouzhirong/configx/blob/master/docs/images/config_messagesource.png)![国际化消息配置文件](https://github.com/zouzhirong/configx/blob/master/docs/images/messages.png)

最后，再任意会被扫描到的类上加上@EnableMessageSource注解。