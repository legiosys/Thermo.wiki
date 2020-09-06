### postgres
```
docker pull postgres
docker run --name postgres -e POSTGRES_PASSWORD=Passw0rd! -p 5432:5432 -d postgres
```
### webapi
```
docker pull legiosystems/thermoserverwebapi
docker run -p 8000:80 --name WebApi --link postgres -d legiosystems/thermoserverwebapi
```