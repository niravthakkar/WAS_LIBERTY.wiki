### Using WAS Liberty

_**General Notes:**_ 	 
_When following the steps below please use a standard permission user unless otherwise specified._

### Using WAS Liberty

**WAS Liberty** has been successfully tested on Linux on z Systems. The following instructions can be used for RHEL 7.1/6.6 and SLES 12/11.


### Step 1: Pull websphere liberty image with tag javaee7
*	docker pull s390x/websphere-liberty:javaee7

### Step 2: On Host VM, download  DefaultServletEngine.zip
1. Get the DefaultServletEngine

        cd /<src_root>
        wget https://github.com/WASdev/sample.servlet/releases/download/V1/DefaultServletEngine.zip
		
2. Extract DefaultServletEngine.zip, Extracted folder will contain file DefaultServletEngine/dropins/Sample1.war

        unzip /<src_root>/DefaultServletEngine.zip

### Step 3:	Start a container	
1.  The container is to be started in the background with the HTTP and HTTPS ports mapped to 80 and 443 respectively. Also, mount Sample1 .WAR file in the dropins directory.

        docker run -d -p 80:9080 -p 443:9443 -v /<src_root>/DefaultServletEngine/dropins/Sample1.war:/config/dropins/Sample1.war   s390x/websphere-liberty:javaee7

4. When the server is started, you can browse to `http://<host-ip>/Sample1/SimpleServlet`
