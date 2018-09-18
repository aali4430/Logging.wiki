<?xml version="1.0" encoding="UTF-8"?>
<configuration>

  <system.web>
    <compilation targetFramework="4.6.1" />
    <httpRuntime targetFramework="4.6" />
  </system.web>

<system.diagnostics>
    <trace autoflush="true"/>
    <sources>
      <source name="System.ServiceModel" switchValue="All" propagateActivity="true">
        <listeners>
          <add name="xmlTraceListener" />
        </listeners>
      </source>
      <source name="System.ServiceModel.MessageLogging" switchValue="All">
        <listeners>
          <add name="xmlTraceListener" />              
        </listeners>
      </source>
    </sources>
    <sharedListeners>
      <add name="xmlTraceListener"
          type="System.Diagnostics.XmlWriterTraceListener"
          initializeData="C:\Logs\SoapMessageLog\messagelog.svclog" traceOutputOptions="Timestamp" />
    </sharedListeners>
  </system.diagnostics>

  <system.serviceModel>
<diagnostics>
        <messageLogging
          logEntireMessage="true"
          logMalformedMessages="true"
          logMessagesAtServiceLevel="true"
          logMessagesAtTransportLevel="true"
          maxMessagesToLog="2147483647"
          maxSizeOfMessageToLog="2147483647"
        />
</diagnostics>
<protocolMapping>
      <add scheme="http" binding="basicHttpBinding" bindingConfiguration="WebServiceSoapBinding" />
    </protocolMapping>
    <!-- Service Behaviors-->
    <behaviors>
      <serviceBehaviors>
        <behavior name="WebServiceBehavior">
          <serviceMetadata httpGetEnabled="true" />
          <serviceDebug includeExceptionDetailInFaults="true" />
          <useRequestHeadersForMetadataAddress />
        </behavior>
      </serviceBehaviors>
    </behaviors>

    <!-- Bindings-->
    <bindings>
      <basicHttpBinding>
        <binding name="WebServiceSoapBinding" closeTimeout="00:01:00" openTimeout="00:01:00" receiveTimeout="00:10:00" sendTimeout="00:01:00" allowCookies="false" bypassProxyOnLocal="false" hostNameComparisonMode="StrongWildcard" maxBufferSize="2147483647" maxBufferPoolSize="2147483647" maxReceivedMessageSize="2147483647" messageEncoding="Text" textEncoding="utf-8" transferMode="Buffered" useDefaultWebProxy="true">
          <readerQuotas maxDepth="32" maxStringContentLength="2147483647" maxArrayLength="2147483647" maxBytesPerRead="2147483647" maxNameTableCharCount="2147483647" />
          <security mode="None">
            <transport clientCredentialType="None" proxyCredentialType="None" realm="" />
            <message clientCredentialType="UserName" algorithmSuite="Default" />
          </security>
        </binding>
      </basicHttpBinding>
    </bindings>

    <!-- Addressing-->
    <services>
      <service name="WebService" behaviorConfiguration="WebServiceBehavior">
        <endpoint address="" binding="basicHttpBinding" bindingConfiguration="WebServiceSoapBinding" contract="WebServicePortType" name="WebServicePort">
          <identity>
            <dns value="localhost" />
          </identity>
        </endpoint>       
      </service>
    </services>

  </system.serviceModel>

  <system.webServer>
  
    <directoryBrowse enabled="false" />
    <modules>
      <remove name="ServiceModel" />
    </modules>
        <rewrite>
            <rules>
                <rule >
                    <match  />
                    <action type="Rewrite" appendQueryString="false" logRewrittenUrl="true" />
                </rule>
            </rules>
        </rewrite>
        <defaultDocument>
            <files>
                <remove value="iisstart.htm" />
                <remove value="index.html" />
                <remove value="default.aspx" />
                <remove value="index.htm" />
                <remove value="Default.asp" />
                <remove value="Default.htm" />
                <add value="WebService.svc" />
            </files>
        </defaultDocument>
  </system.webServer>

  <connectionStrings>

     <add name="ConnectionString" connectionString="Data Source=127.0.0.1;Initial Catalog=NorthWind;Persist Security Info=True;User ID=db1;Password=dbpwd;Connection Timeout=100;Max Pool Size=500" providerName="System.Data.SqlClient" />  

</connectionStrings>
</configuration>
