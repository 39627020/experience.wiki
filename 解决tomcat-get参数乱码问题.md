下面是其中一种解决办法，你可以试试 

修改tomcat的conf/server.xml文件   
`
<Connector port="8080" protocol="HTTP/1.1" 
               connectionTimeout="20000" 
               redirectPort="8443" /> 
`  
改成   
`
<Connector port="8080" protocol="HTTP/1.1" 
               connectionTimeout="20000" 
               redirectPort="8443" URIEncoding="UTF-8"/> 
`  
