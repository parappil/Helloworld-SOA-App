**1. `src/oracle/soa/composite.xml`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<composite name="HelloWorldComposite"
           xmlns="http://xmlns.oracle.com/sca/1.0"
           xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:wsp="http://schemas.xmlsoap.org/ws/2004/09/policy"
           xmlns:orawsp="http://schemas.oracle.com/ws/2006/01/policy"
           xmlns:ui="http://xmlns.oracle.com/soa/designer/"
           revision="1.0">

  <service name="HelloWorldService" ui:wsdlLocation="wsdl/HelloWorld.wsdl">
    <interface.wsdl interface="http://helloworld.example.com/HelloWorld#wsdl.interface(HelloWorld)"/>
    <binding.ws port="http://helloworld.example.com/HelloWorld#wsdl.port(HelloWorldPort)" location="wsdl/HelloWorld.wsdl" soapVersion="1.1">
      <wsp:PolicyReference URI="oracle/http_basic_auth_policy" orawsp:category="security"/>
    </binding.ws>
  </service>

  <component name="HelloWorldBPEL">
    <implementation.bpel src="bpel/HelloWorldBPEL.bpel"/>
  </component>

  <wire service="HelloWorldService" component="HelloWorldBPEL"/>
</composite>
```

**2. `src/oracle/soa/wsdl/HelloWorld.wsdl`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<wsdl:definitions
     name="HelloWorld"
     targetNamespace="http://helloworld.example.com/HelloWorld"
     xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
     xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
     xmlns:tns="http://helloworld.example.com/HelloWorld"
     xmlns:xsd="http://www.w3.org/2001/XMLSchema">

    <wsdl:types>
        <xsd:schema targetNamespace="http://helloworld.example.com/HelloWorld">
            <xsd:element name="HelloWorldRequest">
                <xsd:complexType>
                    <xsd:sequence>
                        <xsd:element name="name" type="xsd:string" minOccurs="0"/>
                    </xsd:sequence>
                </xsd:complexType>
            </xsd:element>
            <xsd:element name="HelloWorldResponse">
                <xsd:complexType>
                    <xsd:sequence>
                        <xsd:element name="greeting" type="xsd:string"/>
                    </xsd:sequence>
                </xsd:complexType>
            </xsd:element>
        </xsd:schema>
    </wsdl:types>

    <wsdl:message name="HelloWorldRequestMessage">
        <wsdl:part name="parameters" element="tns:HelloWorldRequest"/>
    </wsdl:message>

    <wsdl:message name="HelloWorldResponseMessage">
        <wsdl:part name="parameters" element="tns:HelloWorldResponse"/>
    </wsdl:message>

    <wsdl:portType name="HelloWorld">
        <wsdl:operation name="sayHello">
            <wsdl:input message="tns:HelloWorldRequestMessage"/>
            <wsdl:output message="tns:HelloWorldResponseMessage"/>
        </wsdl:operation>
    </wsdl:portType>

    <wsdl:binding name="HelloWorldBinding" type="tns:HelloWorld">
        <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
        <wsdl:operation name="sayHello">
            <soap:operation soapAction="sayHello"/>
            <wsdl:input>
                <soap:body use="literal"/>
            </wsdl:input>
            <wsdl:output>
                <soap:body use="literal"/>
            </wsdl:output>
        </wsdl:operation>
    </wsdl:binding>

    <wsdl:service name="HelloWorldService">
        <wsdl:port name="HelloWorldPort" binding="tns:HelloWorldBinding">
            <soap:address location="http://localhost:7001/soa-infra/services/default/HelloWorldComposite/HelloWorldService"/>
        </wsdl:port>
    </wsdl:service>
</wsdl:definitions>
```

**3. `src/oracle/soa/schema/HelloWorld.xsd`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<schema targetNamespace="http://helloworld.example.com/HelloWorld"
        elementFormDefault="qualified"
        xmlns="http://www.w3.org/2001/XMLSchema">

    <element name="HelloWorldRequest">
        <complexType>
            <sequence>
                <element name="name" type="string" minOccurs="0"/>
            </sequence>
        </complexType>
    </element>

    <element name="HelloWorldResponse">
        <complexType>
            <sequence>
                <element name="greeting" type="string"/>
            </sequence>
        </complexType>
    </element>
</schema>
```

**4. `src/oracle/soa/bpel/HelloWorldBPEL.bpel`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<process
    name="HelloWorldBPEL"
    targetNamespace="http://helloworld.example.com/HelloWorldBPEL"
    xmlns="http://docs.oasis-open.org/wsbpel/2.0/process/executable"
    xmlns:bpel="http://docs.oasis-open.org/wsbpel/2.0/process/executable"
    xmlns:ns1="http://helloworld.example.com/HelloWorld"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">

    <import namespace="http://helloworld.example.com/HelloWorld" location="../wsdl/HelloWorld.wsdl" importType="http://schemas.xmlsoap.org/wsdl/"/>

    <partnerLinks>
        <partnerLink name="HelloWorldService" partnerLinkType="ns1:HelloWorldPLT" myRole="HelloWorldProvider"/>
    </partnerLinks>

    <variables>
        <variable name="inputVariable" messageType="ns1:HelloWorldRequestMessage"/>
        <variable name="outputVariable" messageType="ns1:HelloWorldResponseMessage"/>
    </variables>

    <sequence>
        <receive name="receiveInput" partnerLink="HelloWorldService" portType="ns1:HelloWorld" operation="sayHello" variable="inputVariable" createInstance="yes"/>
        <assign name="assignOutput">
            <copy>
                <from expression="if(bpws:empty(bpws:getVariableData('inputVariable', 'parameters/name')), 'Hello, World!', concat('Hello, ', bpws:getVariableData('inputVariable', 'parameters/name'), '!'))"/>
                <to variable="outputVariable" part="parameters" query="/ns1:HelloWorldResponse/ns1:greeting"/>
            </copy>
        </assign>
        <reply name="replyOutput" partnerLink="HelloWorldService" portType="ns1:HelloWorld" operation="sayHello" variable="outputVariable"/>
    </sequence>
</process>
```

**5. `src/oracle/soa/jca/Empty.jca`**
```xml
<adapter-config name="Empty" adapter="EmptyAdapter" wsdlLocation="HelloWorld.wsdl" xmlns="http://platform.integration.oracle/blocks/adapter/fw/metadata">
  <connection-factory location="eis/Empty/EmptyAdapter"/>
  <endpoint-interaction>
    <interaction-spec className="EmptyInteractionSpec">
    </interaction-spec>
  </endpoint-interaction>

</adapter-config>
```

**6. `pom.xml`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>HelloWorldSOA</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>soa-composite</packaging>

    <dependencies>
        <dependency>
            <groupId>com.oracle.soa</groupId>
            <artifactId>soa-common</artifactId>
            <version>12.2.1-3.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>com.oracle.soa.plugin</groupId>
                <artifactId>oracle-soa-maven-plugin</artifactId>
                <version>12.2.1-3.0</version>
                <configuration>
                    <composite>${project.basedir}/src/oracle/soa/composite.xml</composite>
                    <soaServerHost>localhost</soaServerHost>
                    <soaServerPort>7001</soaServerPort>
                    <user>weblogic</user>
                    <password>welcome1</password>
                </configuration>
                <executions>
                    <execution>
                        <phase>deploy</phase>
                        <goals>
                            <goal>deploy</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

**7. `HelloWorldSOA.jpr`**
```xml
<?xml version = '1.0' encoding = 'UTF-8'?>
<jpr:project xmlns:jpr="http://xmlns.oracle.com/ide/project">
   <hash n="component-versions">
      <value n="oracle.ide.model.Project" v="12.2.1.3.0"/>
      <value n="oracle.jdevimpl.deploy.jDeploymentProject" v="12.2.1.3.0"/>
      <value n="oracle.jdevimpl.webservices.WebServicesProject" v="12.2.1.3.0"/>
      <value n="oracle.mds.internal.dt.deploy.MarDeployer" v="12.2.1.3.0"/>
      <value n="oracle.mds.internal.dt.ide.MDSProject" v="12.2.1.3.0"/>
      <value n="oracle.soa.ide.ext.designer.ca.CAProject" v="12.2.1.3.0"/>
      <value n="oracle.toplink.workbench.addin.PLSQLProject" v="12.2.1.3.0"/>
      <value n="oracle.toplink.workbench.addin.TopLinkProject" v="12.2.1.3.0"/>
   </hash>
   <list n="contentSets">
      <string v="oracle.jdeveloper.model.PathsConfiguration/soaContentSet"/>
      <string v="oracle.mds.internal.dt.ide.MDSProject/MDSContentSet"/>
      <string v="oracle.jdeveloper.model.PathsConfiguration/javaContentSet"/>
      <string v="oracle.ide.model.ResourcePaths/contentSet"/>
      <string v="oracle.jdeveloper.offlinedb.model.OfflineDBProject/offlineDBContentSet"/>
      <string v="oracle.toplink.workbench.addin.TopLinkProject/toplinkContentSet"/>
      <string v="oracle.jdevimpl.deploy.jDeploymentProject/jDeploymentContentSet"/>
   </list>
   <value n="defaultPackage" v="HelloWorldSOA"/>
   <hash n="oracle.ide.model.TechnologyScopeConfiguration">
      <list n="technologyScope">
         <string v="SOA"/>
      </list>
   </hash>
   <hash n="oracle.jdevimpl.config.JProjectPaths">
      <url n="outputDirectory" path="classes/"/>
   </hash>
</jpr:project>
```