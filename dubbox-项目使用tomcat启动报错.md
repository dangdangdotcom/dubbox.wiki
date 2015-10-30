### dubbo.xml
`<!--使用REST风格-->`
`<dubbo:protocol name="rest" server="servlet"/>`

### application.xml
    `<context-param>`
        `<param-name>contextConfigLocation</param-name>`
        `<param-value>/WEB-INF/conf/*.xml</param-value>`
    `</context-param>`

    `<listener>`
        `<listener-class>com.alibaba.dubbo.remoting.http.servlet.BootstrapListener</listener-class>`
    `</listener>`

    `<listener>`
        `<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>`
    `</listener>`

    `<servlet>`
        `<servlet-name>dispatcher</servlet-name>`
        `<servlet-class>com.alibaba.dubbo.remoting.http.servlet.DispatcherServlet</servlet-class>`
        `<load-on-startup>1</load-on-startup>`
    `</servlet>`

    `<servlet-mapping>`
        `<servlet-name>dispatcher</servlet-name>`
        `<url-pattern>/*</url-pattern>`
    `</servlet-mapping>`


### 错误信息：
`2015-10-30 16:25:27 ERROR ContextLoader:336 - Context initialization failed`
`java.lang.IncompatibleClassChangeError: Implementing class`
	`at java.lang.ClassLoader.defineClass1(Native Method)`
	`at java.lang.ClassLoader.defineClass(ClassLoader.java:800)`
	`at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)`
	`at org.apache.catalina.loader.WebappClassLoader.findClassInternal(WebappClassLoader.java:2854)`
	`at org.apache.catalina.loader.WebappClassLoader.findClass(WebappClassLoader.java:1159)`
	`at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1647)`
	`at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1526)`
	`at org.jboss.resteasy.spi.ResteasyDeployment.start(ResteasyDeployment.java:81)`
	`at org.jboss.resteasy.plugins.server.servlet.ServletContainerDispatcher.init(ServletContainerDispatcher.java:112)`
	`at org.jboss.resteasy.plugins.server.servlet.HttpServletDispatcher.init(HttpServletDispatcher.java:36)`
	`at com.alibaba.dubbo.rpc.protocol.rest.DubboHttpServer.doStart(DubboHttpServer.java:73)`
	`at com.alibaba.dubbo.rpc.protocol.rest.BaseRestServer.start(BaseRestServer.java:38)`
	`at com.alibaba.dubbo.rpc.protocol.rest.RestProtocol.doExport(RestProtocol.java:89)`
	`at com.alibaba.dubbo.rpc.protocol.AbstractProxyProtocol.export(AbstractProxyProtocol.java:69)`
	`at com.alibaba.dubbo.rpc.protocol.ProtocolFilterWrapper.export(ProtocolFilterWrapper.java:55)`
	`at com.alibaba.dubbo.rpc.protocol.ProtocolListenerWrapper.export(ProtocolListenerWrapper.java:56)`
	`at com.alibaba.dubbo.rpc.Protocol$Adpative.export(Protocol$Adpative.java)`
	`at com.alibaba.dubbo.registry.integration.RegistryProtocol.doLocalExport(RegistryProtocol.java:153)`
	`at com.alibaba.dubbo.registry.integration.RegistryProtocol.export(RegistryProtocol.java:107)`
	`at com.alibaba.dubbo.rpc.protocol.ProtocolFilterWrapper.export(ProtocolFilterWrapper.java:53)`
	`at com.alibaba.dubbo.rpc.protocol.ProtocolListenerWrapper.export(ProtocolListenerWrapper.java:54)`
	`at com.alibaba.dubbo.rpc.Protocol$Adpative.export(Protocol$Adpative.java)`
	`at com.alibaba.dubbo.config.ServiceConfig.doExportUrlsFor1Protocol(ServiceConfig.java:489)`
	`at com.alibaba.dubbo.config.ServiceConfig.doExportUrls(ServiceConfig.java:285)`
	`at com.alibaba.dubbo.config.ServiceConfig.doExport(ServiceConfig.java:246)`
	`at com.alibaba.dubbo.config.ServiceConfig.export(ServiceConfig.java:145)`
	`at com.alibaba.dubbo.config.spring.ServiceBean.onApplicationEvent(ServiceBean.java:110)`
	`at org.springframework.context.event.SimpleApplicationEventMulticaster.multicastEvent(SimpleApplicationEventMulticaster.java:96)`
	`at org.springframework.context.support.AbstractApplicationContext.publishEvent(AbstractApplicationContext.java:334)`
	`at org.springframework.context.support.AbstractApplicationContext.finishRefresh(AbstractApplicationContext.java:948)`
	`at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:482)`
	`at org.springframework.web.context.ContextLoader.configureAndRefreshWebApplicationContext(ContextLoader.java:410)`
	`at org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:306)`
	`at org.springframework.web.context.ContextLoaderListener.contextInitialized(ContextLoaderListener.java:112)`
	`at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4206)`
	`at org.apache.catalina.core.StandardContext.start(StandardContext.java:4705)`
	`at org.apache.catalina.core.ContainerBase.addChildInternal(ContainerBase.java:799)`
	`at org.apache.catalina.core.ContainerBase.addChild(ContainerBase.java:779)`
	`at org.apache.catalina.core.StandardHost.addChild(StandardHost.java:601)`
	`at org.apache.catalina.startup.HostConfig.manageApp(HostConfig.java:1429)`
	`at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)`
	`at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)`
	`at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)`
	`at java.lang.reflect.Method.invoke(Method.java:606)`
	`at org.apache.tomcat.util.modeler.BaseModelMBean.invoke(BaseModelMBean.java:297)`
	`at com.sun.jmx.interceptor.DefaultMBeanServerInterceptor.invoke(DefaultMBeanServerInterceptor.java:819)`
	`at com.sun.jmx.mbeanserver.JmxMBeanServer.invoke(JmxMBeanServer.java:801)`
	`at org.apache.catalina.mbeans.MBeanFactory.createStandardContext(MBeanFactory.java:631)`
	`at org.apache.catalina.mbeans.MBeanFactory.createStandardContext(MBeanFactory.java:568)`
	`at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)`
	`at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)`
	`at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)`
	`at java.lang.reflect.Method.invoke(Method.java:606)`
	`at org.apache.tomcat.util.modeler.BaseModelMBean.invoke(BaseModelMBean.java:295)`
	`at com.sun.jmx.interceptor.DefaultMBeanServerInterceptor.invoke(DefaultMBeanServerInterceptor.java:819)`
	`at com.sun.jmx.mbeanserver.JmxMBeanServer.invoke(JmxMBeanServer.java:801)`
	`at javax.management.remote.rmi.RMIConnectionImpl.doOperation(RMIConnectionImpl.java:1487)`
	`at javax.management.remote.rmi.RMIConnectionImpl.access00(RMIConnectionImpl.java:97)`
	`at javax.management.remote.rmi.RMIConnectionImpl$PrivilegedOperation.run(RMIConnectionImpl.java:1328)`
	`at javax.management.remote.rmi.RMIConnectionImpl.doPrivilegedOperation(RMIConnectionImpl.java:1420)`
	`at javax.management.remote.rmi.RMIConnectionImpl.invoke(RMIConnectionImpl.java:848)`
	`at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)`
	`at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)`
	`at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)`
	`at java.lang.reflect.Method.invoke(Method.java:606)`
	`at sun.rmi.server.UnicastServerRef.dispatch(UnicastServerRef.java:322)`
	`at sun.rmi.transport.Transport.run(Transport.java:177)`
	`at sun.rmi.transport.Transport.run(Transport.java:174)`
	`at java.security.AccessController.doPrivileged(Native Method)`
	`at sun.rmi.transport.Transport.serviceCall(Transport.java:173)`
	`at sun.rmi.transport.tcp.TCPTransport.handleMessages(TCPTransport.java:556)`
	`at sun.rmi.transport.tcp.TCPTransport$ConnectionHandler.run0(TCPTransport.java:811)`
	`at sun.rmi.transport.tcp.TCPTransport$ConnectionHandler.run(TCPTransport.java:670)`
	`at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)`
	`at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)`
	`at java.lang.Thread.run(Thread.java:744)`
