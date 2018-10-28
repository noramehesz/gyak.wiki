# Docker



## Docker image
A docker image készítéséhez készítettem egy másik repo-t TemalabDocker néven, mivel a projekt amivel eddig dolgoztam rendelkezet GUI-val, ide egy e nélküli projekt került fel, ami jelenleg még csak egy Hello World. 

A **Dockerfile**-t a root könyvtárába tettem a projektnek, és a tartalma az alábbi: 

```ruby
FROM java:8
COPY . /src/main
WORKDIR /src/main
RUN mkdir Main.java
```

## Docker build
Az alábbi kóddal:
```ruby
docker build -f Dockerfile -t demo .
```
Az eredmény az alábbi képen látható:

![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/44902183_1750145435095600_2425486311155564544_n.png?_nc_cat=107&_nc_ht=scontent-vie1-1.xx&oh=5c33b166649753cc7cd3d2b53f5aee00&oe=5C4FC85D)


## Docker run
```ruby
docker run demo
```

Erre a parancsra legjobb esetben semmi nem történt, de legalább nem volt error.


Érdekesség  hogy a "docker images" parancsea megkapom az én image-met:

![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/45045135_274026463318612_3466583725121208320_n.png?_nc_cat=102&_nc_ht=scontent-vie1-1.xx&oh=3a19a2fa3ccaf1f89dbf5273bb96cc6a&oe=5C81A5E2)

Az IMAGE ID is egyezik, viszont "docker container ps"-re semmit nem kapok:

![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/44920400_438657089991860_584937913939132416_n.png?_nc_cat=108&_nc_ht=scontent-vie1-1.xx&oh=a9d64d2ab481b6fdf7ca462cf17fd085&oe=5C7E003D)


Egy jar file kézítése után, aminek mappájába betettem a dockerfile-t, ezek után buildeltem és runoltam:
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/44987664_281866005785963_8091104003477209088_n.png?_nc_cat=109&_nc_ht=scontent-vie1-1.xx&oh=288405f132db6f68d088e6393ae8db4f&oe=5C44BC1D)

Ekkor a Dockerfile-om tartalma : 
```ruby
FROM java:8
WORKDIR /
ADD example-gradle.jar example-gradle.jar
CMD java -jar example-gradle.jar
```


Felhasználtam: 

[dockerfile help for java](https://hub.docker.com/_/java/)

https://codefresh.io/docker-tutorial/java_docker_pipeline/

https://examples.javacodegeeks.com/devops/docker/docker-hello-world-example/