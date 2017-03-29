### $ Class.isInstance vs Class.isAssignableFrom

`clazz.isAssignableFrom(Foo.class)` will be true whenever the class represented by the `clazz` object is a superclass or superinterface of `Foo`.

`clazz.isInstance(obj)` will be true whenever the object `obj` is an instance of the class `clazz`.

That is:

`clazz.isAssignableFrom(obj.getClass()) == clazz.isInstance(obj)`
is always true.

---------------
### $ Spring map injection does not support non-String as key
spring config file:
```xml
    <bean id="cctvProxy.cctvDataStore" class="com.mwi.cad.cctvproxy.CctvDataStore" init-method="init">
    <property name="cctvImageFolder" value="${cctvProxy.cctvImageFolder}" />
    <property name="cctvImageFileNameTemplate" value="${cctvProxy.cctvImageFileNameTemplate}" />
        <property name="subSysDataStoreMap">
            <map>
                <entry key="${cctvProxy.subsysIdPapSip}" value-ref="cctvProxy.subSysDataStorePapSip" />
                <entry key="${cctvProxy.subsysIdRistvMgmt}" value-ref="cctvProxy.subSysDataStoreRistvMgmt" />
                <entry key="${cctvProxy.subsysIdTrainRistv}" value-ref="cctvProxy.subSysDataStoreTrainRistv" />
            </map>
        </property>
```
Java code:
```java
    private Map<String, CctvDataStoreSubSystem> subSysDataStoreMap
            = new HashMap<Long, CctvDataStoreSubSystem>();
...
    public void setSubSysDataStoreMap(final Map<Long, CctvDataStoreSubSystem> asubSysDataStoreMap) {
        subSysDataStoreMap = asubSysDataStoreMap;
    }

```

Will have exception at:
```java
    List<Long> subsysIdList;
    subsysIdList = new ArrayList(subSysDataStoreMap.keySet());
    for (long subsysId : subsysIdList) {  // GOT EXCEPTION HERE: String cannot converted to Long
```

### $ JMX
#### Standard MBean
##### >MBean Interface
By convention, an MBean interface takes the name of the Java class that implements it, with the suffix MBean added. Example in CAD:
```java
    public interface JmxMapMBean {
    }
```
##### >MBean Implementation
Example in CAD:
```java
    public class jmxMap implements JmxMapMBean {
    }
```
##### >Creating a JMX Agent to Manage a Resource
```java
    MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
    objName = new ObjectName(roleTypeMapMbeanName);
    mbean = new JmxMap(roleTypeMap);
    mbs.registerMBean(mbean, objName);
```
##### >Creating an RMI Connector Client
```java
    // create JMX connector
    JMXServiceURL url = new JMXServiceURL(jmxServiceURL);
    JMXConnector jmxConn = JMXConnectorFactory.newJMXConnector(url, null);
    // connect to JMX
    jmxConn.connect();
    // get MBean connection if JMX is connected
    MBeanServerConnection mbeanConn = jmxConn.getMBeanServerConnection();
```
##### >Performing Operations on Remote MBeans via Proxies
```java
    // Get a MBean proxy for JmxMapMBean interface
    ObjectName nameObj = new ObjectName(mbeanName);
    proxy = JMX.newMBeanProxy(mbeanConn, nameObj, JmxMapMBean.class);
```
