### Procedure
* Download and install [VSCode](https://code.visualstudio.com/download) in your laptop/workstation.
* Install [Remote-Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) extension in VSCode. 
* Fork the repository to your Github profile by clicking on the icon as in the image below
  ![github-fork](img/github-fork.png)
* In the terminal, Clone the repository from Github using the command
  ```
  git clone https://github.com/TIC4302/2022-example-app
  ```
  *Replace the github URL with URL from your repository*
* Navigate to the directory Environment using the command 
  ```
  cd 2022-example-app/environment
  ```
* Bring up the environment
  ```
  vagrant up
  ```
* Extract the ssh config from the environment folder using the command 
  ```
  vagrant ssh-config > sshconfig
  ```
* Copy the extracted ssh config to your default SSH config file in your laptop and connect to the VM using *Remote Development* extension
  ![Contents of sshconfig file extracted](img/sshconfig-file.png)
  ![Location of default SSH config file in Laptop](img/default-config.png)
  ![Contents copied from sshconfig to SSH config file](img/modified-default-config.png)
  ![VSCode-with-vm](img/vscode-with-vm.png)


### Checklist
* To check if git is installed 
  ```
  git --version
  ```
* To check if python is installed 
  ```
  python3 --version
  ```
* To check if docker is installed 
  ```
  docker --version
  ```
* To check if database is installed and running use the following command
  ```
  mysql --version
  sudo service mysql status
  ```
* To install requirement of the application, navigate to the web app repository folder, and execute this following command
  ```
  pip3 install -r requirements.txt
  ```
* Finally to check if the app is working, navigate to the repository folder and use the following commands
  ```
  pip install -r requirements.txt
  python3 chaimtube.py
  ```


### Optional Configuration
**Configure github username in the repository** 
* Change the current working directory to the local repository where you want to configure the name that is associated with your Git commits.
  ```
  git config user.name "username"
  ```
  
* To Confirm that you have set the Git username correctly, use the command below 
  ```
  git config user.name
  ```
