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
sudo yum update
sudo yum groupinstall "Development Tools"
sudo yum install zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
git clone https://github.com/Rainerino/CPEN-321.git

# docker
sudo amazon-linux-extras install docker
sudo service docker start
sudo usermod -a -G docker ec2-user

# docker-compose
sudo curl -L https://github.com/docker/compose/releases/download/1.20.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```
https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171
https://github.com/ohmyzsh/ohmyzsh
https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html
run the server
```bash
ssh -i "xps15.pem" ec2-user@ec2-18-191-87-244.us-east-2.compute.amazonaws.com
npm start
```
Make sure the database is running

https://cloud.mongodb.com/v2/5dae42de553855dcf515e417#clusters

## Google access/testing

### Step 1
https://developers.google.com/oauthplayground/

check
- Google calendar API v3: https://www.googleapis.com/auth/calendar.readonly
- Google OAuth2 API v2: https://www.googleapis.com/auth/userinfo.email
- Google OAuth2 API v2: https://www.googleapis.com/auth/userinfo.profile

### Step 2
click: exchange auth code for token, should be at this page: https://gyazo.com/4fe9de2ed10ac2cd8cb3f418d52294ae

copy the JSON body and use it as a request to the google endpoints (works for both):
example JSON body (on the same page that you request for tokens): https://gyazo.com/46b026c3dcf77b1f8fb86237d3836196

### Step 3
Do a POST request at http://localhost:3000/users/google-oauth, on success you should receive a JSON Web Token as a response. 
ex. https://gyazo.com/d17b75cebd3200274fe14e8985f36989

Do a POST request at http://localhost:3000/users/google-calendar, on success you should receive { "list": "events" } since we aren't returning an actual list yet, but there should be a printout to the command prompt of all ****recurring**** events within the next week. The timezone used is 7 hours ahead so make your dummy events at least 7 hours from this point (but this doesn't matter because recurring events within a week are still captured).
ex. https://gyazo.com/5e7a2e74dfbc58cb71e8405a1e03ed46

**I want to stress that only recurring events will be printed, so set events to recurring when on the google calendar before doing the request**

User signup and signin (in-app without google) are also working, an example request: https://gyazo.com/739a8ad06f5fe749363a023dafc3df30. As expected, the signup URL is http://localhost:3000/users/signup and signin 
URL is http://localhost:3000/users/signin

### Step 4

All trivial cases with respect to duplicate users and trying to sign in without signing up are covered, except for when a user tries to sign up with both google and in-app where they have the same email for both. In this case there will be two users with the same email, but there can't be any more duplicate accounts with that email made after that.

## How JWT Works
We'll be using the /user/secret endpoint for this tutorial, it's just a dummy endpoint that responds with 
{"secret":"resource} as the response to indicate that the request worked.

### Step 1
First we make a request to sign up with a new user or log in with an existing one in order to receive a JWT as part of the response:
https://i.gyazo.com/d7cf8d4b8cabb8c5d3c56cb7ce0ff17d.png

### Step 2
Then we copy paste that JWT as a header to /user/secret by naming the key "Authorization" and making its value the JWT: https://i.gyazo.com/17f2483edfac5d66337cd536668bd776.png

### Step 3
Finally we send the GET request to /user/secret (can be an empty request body) and should receive a response code of 200 and the JSON: https://i.gyazo.com/ca5b62b44297cb96c8a46fe78e4d4400.png


