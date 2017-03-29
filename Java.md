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
