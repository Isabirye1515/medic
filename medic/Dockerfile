FROM tomcat:9.0-jdk21-temurin

# Remove default Tomcat webapps
RUN rm -rf /usr/local/tomcat/webapps/*

WORKDIR /usr/local/tomcat/webapps/

COPY target/*.war ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]
