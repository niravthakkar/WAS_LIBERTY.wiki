### WAS Liberty

WebSphere Liberty is a fast, dynamic, easy-to-use Java EE application server. Ideal for developers but also ready for production, on-premise or in the cloud.

Docker Image for WAS Liberty(s390x) is available on docker hub, which can be used to run the required application

#### 1. Pull WebSphere Liberty image
	docker pull s390x/websphere-liberty:javaee7

#### 2. Following steps are used to Run a sample application on WAS Liberty

1. Get the DefaultServletEngine

        cd /<src_root>
        wget https://github.com/WASdev/sample.servlet/releases/download/V1/DefaultServletEngine.zip
		
2. Extract DefaultServletEngine.zip, Extracted folder will contain file DefaultServletEngine/dropins/Sample1.war

        unzip /<src_root>/DefaultServletEngine.zip

#### 3:	Start a container using the WAS Liberty image pulled above	
1.  The container is to be started in the background with the HTTP and HTTPS ports mapped to 80 and 443 respectively. Also, mount Sample1 .WAR file in the dropins directory.

        docker run -d -p 80:9080 -p 443:9443 -v /<src_root>/DefaultServletEngine/dropins/Sample1.war:/config/dropins/Sample1.war   s390x/websphere-liberty:javaee7

2. When the server is started, you can browse to `http://<host-ip>/Sample1/SimpleServlet`
