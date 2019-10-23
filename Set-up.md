## Docker

- upgrade window 10 home to window 10 pro/education/enterprise
- install docker: https://docs.docker.com/docker-for-windows/install/ (it will take a while, get a tea or something)
- enable the experimental feature: https://github.com/nodejs/docker-node/issues/941
- open PowerShell with window key + r
- type in `docker --version`, make sure that it runs. 

## VScode
- Docker: if you don't want to remember all the contains, this extension will visualize them for you. 
 
## Database
- run mysql 
```bash
docker-compose up db #run at the same directory with docker-compose.yml
```

- run backend controller ith database
```bash
docker-compose up # run the whole backend
```

- stop 
Note that, this will run in the background. 
```bash
docker ps # find the name of the docker image running
docker stop cpen-321_base_1 # stop the container
docker rm cpen-321_base_1 # remove the container
```

- database login info
```bash
MYSQL_DATABASE: 'backend'
MYSQL_USER: 'user'
MYSQL_PASSWORD: 'studybuddy'
MYSQL_ROOT_PASSWORD: 'admin'
```

```bash
sequelize model:generate --name User --attributes firstName:string,lastName:string,email:string,userName:string,password:string,facebookAPIToken:string
sequelize model:generate --name Calendar --attributes calendarName:string
sequelize model:generate --name Event --attributes time:date,duration:integer,eventName:string
sequelize model:generate --name Group --attributes groupname:string,groupId:string
```


## Android Studio

## AWS EC2
```bash
sudo yum groupinstall "Development Tools"
```