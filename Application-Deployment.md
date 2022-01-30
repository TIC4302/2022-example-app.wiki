The application will be deployed to Docker hub repository. 

### Information required
* An account in [Dockerhub](https://hub.docker.com/)
* Create a Token to be used in Github secrets for automation


## Steps to Deploy Application Docker Image in DockerHub
### Creating Token for Github Actions
* Login to docker hub [here](https://hub.docker.com/)
  ![dokcerhub-login](img/dockerhub-login.png)

* Click on "Create a repository" to store and deploy your docker images and fill in the details and click "Create"
  ![create-repo](img/create-repo.png)

* Once the repo is created, under your profile name click on "Account settings" 
  ![account-settings](img/account-settings.png)

* On the left side of "Account Settings" page click on "Security" tab to view "Access Tokens" in your account
  ![security](img/security.png)

* Select the Option "New Access Token" to create a new access token for your account. Fill in the details for your token name and description and click Generate.
  ![new-token](img/new-token.png)

* Copy the token generate in the window that appears, save it to file in your workstation/laptop. 
  ![copy-token](img/copy-token.png)

### Adding DockerHub token to your Github Actions
* Open the Settings in your Github repository
  ![Github-Settings](img/github-settings.png)

* In the "Settings" page on the left side select the "Secrets" option and select the "Actions" tab
  ![Github-Secrets](img/github-secrets.png)

* Select "New repository secret" to add secrets to your repository.
  ![repo-secret](img/repo-secret.png)

* Create a first secret with name "DOCKERHUB_USERNAME" and the value is your dockerhub username. 
> Example below is shown for my dockerhub username "sristisravan" replace it with your username
  ![add-dockeruser](img/add-dockeruser.png)

* Similarly create another secret with "DOCKERHUB_TOKEN" and the value is the token value generate from dockerhub
  ![add-dockertoken](img/add-dockertoken.png)

Thus tokens are added to Github

### Updating the workflow
* Copy the docker repository command from the repository you created in docker hub to be added to the workflow
 ![dockerhub-cmd](img/dockerhub-cmd.png)
> In this case the information I need is `sristisravan\tic4302-demo:`, it may change for you with your username and repository name

* Update the last line of the file `.github\workflows\main.yml` tag with your repository name as shown below
 ![updated-main](img/updated-main.png)




