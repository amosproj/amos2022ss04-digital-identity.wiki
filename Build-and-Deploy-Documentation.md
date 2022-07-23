This page contains the build and deploy guide of the Digital Identity Software.
# Build & Deployment Process
## Prerequisites
[Docker](https://docs.docker.com/get-docker/) will be require to build and deploy our application.
On ubuntu you can install the required tools with:
```bash
sudo apt install docker-compose docker git nano
```

Download the latest version and change to the corresponding folder:
```bash
git clone https://github.com/amosproj/amos2022ss04-digital-identity.git && cd amos2022ss04-digital-identity/
```
Alternatively you can download the latest release from: <https://github.com/amosproj/amos2022ss04-digital-identity/releases/latest/>

## Configuration
For entering the data regarding our mail relay and the Lissi Agent, edit the docker-compose.yml:
```bash
nano docker-compose.yml
```
The following lines arr needed to be adjusted:

# Development Environment
## Docker
Follow the the instructions above. Instead of the `docker-compose.yml` file you have to edit the `docker-compose.dev.yml` file accordingly.
Build up the docker stack with:
```bash
docker-compose -f docker-compose.dev.yml up
```
or
```bash
docker-compose -f docker-compose.dev.yml up -d # (For running in the background)
```

## Manual
### Prerequisites
For setting the development server up following modules are required:
1. Node.js
2. Angular CLI
3. Maven
4. Docker 


You have to clone the project using the following command in a Git Bash terminal:

`git clone https://github.com/amosproj/amos2022ss04-digital-identity.git`

### Frontend

#### Run Frontend
```
cd src/digitalIdentity-frontend/
npm install
ng serve --open
```
Access URL: `http://localhost:4200`

#### Testing Frontend
* For [Testing the Frontend](https://github.com/amosproj/amos2022ss04-digital-identity/blob/main/Documentation/dev/testing/frontend/TestingFrontend.md) see more information here.

### Backend

#### Init mysql database

```
sudo apt install mysql-common # or similar
sudo mysql --password  # type in your root password of linux machine
create database digital_identity;
create user 'didentity'@'%' identified by 'aosai6aH';
grant all on digital_identity.* to 'didentity'@'%';
quit;
```

#### Set up mail relay:

- In `src/digitalIdentity-backend/src/main/resources/application.properties` you have to define the mail settings.
- For a gmail adress you need to create an app password, which you need to enter in the application.properties file. (<https://support.google.com/accounts/answer/185833>)
- A valid section in application.properties could look like this:

```
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=myemail@gmail.com
spring.mail.password=wajorjsyogivfugt
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

#### Set up credential for accessing lissi api:
- In `src/digitalIdentity-backend/src/main/resources/application.properties` you have to define the Credential.
- You can find the Credential in the screenshot in the mail "Links and Information" (19.05.2022) (Field: Client Secret).

```
lissi.client.id= <to be filled>
```

#### Run Backend

```
cd src/digitalIdentity-backend/
./mvnw spring-boot:run
```

#### Testing Backend
* For [Testing the Backend](https://github.com/amosproj/amos2022ss04-digital-identity/blob/main/Documentation/dev/testing/backend/TestingBackend.md) see more information here.