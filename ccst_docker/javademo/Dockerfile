#use base images 
FROM eclipse-temurin:17-jdk-alpine
#set working directory  
WORKDIR /app
#copy source file from working directory 
COPY Hello.java  /app
#compile the code 
RUN javac Hello.java
#run the java code 
CMD [ "java" , "Hello" ]