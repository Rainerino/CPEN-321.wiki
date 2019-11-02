## Documentation
remote rul: [ec2-18-191-87-244.us-east-2.compute.amazonaws.com](ec2-18-191-87-244.us-east-2.compute.amazonaws.com)

database: https://cloud.mongodb.com/v2/5dae42de553855dcf515e417#clusters

documentation: https://rainerino.github.io/CPEN-321/

## Docker

- upgrade window 10 home to window 10 pro/education/enterprise
- install docker: https://docs.docker.com/docker-for-windows/install/ (it will take a while, get a tea or something)
- enable the experimental feature: https://github.com/nodejs/docker-node/issues/941
- open PowerShell with window key + r
- type in `docker --version`, make sure that it runs. 

## VScode
- Docker: if you don't want to remember all the contains, this extension will visualize them for you. 
   code: 'MODULE_NOT_FOUND',
  requireStack: [
    '/home/ec2-user/CPEN-321/controllers/group.js',
    '/home/ec2-user/CPEN-321/app.js'
  ]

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

## Android Studio

## AWS EC2
```bash
sudo yum groupinstall "Development Tools"
```
https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171

run the server
```bash
ssh -i "xps15.pem" ec2-user@ec2-18-191-87-244.us-east-2.compute.amazonaws.com
npm start
```
Make sure the database is running

https://cloud.mongodb.com/v2/5dae42de553855dcf515e417#clusters

## Google access

### Step 1
https://developers.google.com/oauthplayground/

check
- Google calendar API v3: https://www.googleapis.com/auth/calendar.readonly
- Google OAuth2 API v2: https://www.googleapis.com/auth/userinfo.email
- Google OAuth2 API v2: https://www.googleapis.com/auth/userinfo.profile

### Step 2
click: exchange auth code for token

copy the JSON body and use it as a request to the google oauth endpoint