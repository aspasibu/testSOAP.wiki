1. copy spring-instrument-tomcat-{ver}.jar to the Tomcat lib path
1. add to context.xml:

`<Loader loaderClass="org.springframework.instrument.classloading.tomcat.TomcatInstrumentableClassLoader" />`