### WAS Liberty

WebSphere Liberty is a fast, dynamic, easy-to-use Java EE application server. Ideal for developers but also ready for production, on-premise or in the cloud.

Docker Image for WAS Liberty(s390x) is available on docker hub, which can be used to run the required application

#### 1. Pull WebSphere Liberty image
	docker pull s390x/websphere-liberty:javaee7

#### 2. Following steps can be used to run a sample application on WAS Liberty

1. Get the Sample Application (DefaultServletEngine)

        cd /<src_root>
        wget https://github.com/WASdev/sample.servlet/releases/download/V1/DefaultServletEngine.zip
		
2. Extract Sample Application (DefaultServletEngine.zip)

        unzip /<src_root>/DefaultServletEngine.zip

   Extracted folder will contain the file DefaultServletEngine/dropins/Sample1.war

3. Start the WAS Liberty container using the image pulled above. 

        docker run -d -p 80:9080 -p 443:9443 -v /<src_root>/DefaultServletEngine/dropins/Sample1.war:/config/dropins/Sample1.war   s390x/websphere-liberty:javaee7

   The above command starts the container in the background with the HTTP and HTTPS ports mapped to 80 and 443 respectively. Also,Sample1 .WAR file is mounted in the dropins directory.

4. When the server is started, you can browse to `http://<host-ip>/Sample1/SimpleServlet`
