
# Building WAS Liberty

**WAS Liberty** has been successfully built and tested on Linux on z Systems. The following instructions can be used for RHEL 7.1/6.6 and SLES 12/11.

### Version


### Section 1: Pull websphere liberty image with tag javaee7
*	docker pull s390x/websphere-liberty:javaee7

### Section 2: On Host VM, download  DefaultServletEngine.zip
1. Get the DefaultServletEngine

        wget https://github.com/WASdev/sample.servlet/releases/download/V1/DefaultServletEngine.zip
		
2. Extract DefaultServletEngine.zip, Extracted folder will contain file DefaultServletEngine/dropins/Sample1.war

        unzip DefaultServletEngine.zip
		
3. Start a container in the background with the HTTP and HTTPS ports mapped to 80 and 443 respectively. Also, mount Sample1 .WAR file in the dropins directory.

        docker run -d -p 80:9080 -p 443:9443 -v /<BASE_PATH>/DefaultServletEngine/dropins/Sample1.war:/config/dropins/Sample1.war   s390x/websphere-liberty:javaee7

4. When the server is started, you can browse to http://<host-ip>/Sample1/SimpleServlet


### Reference:

http://jmeter.apache.org/
	