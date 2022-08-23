## Install Ubuntu
[How to Install Ubuntu Alongside With Windows in Dual-Boot](https://www.tecmint.com/install-ubuntu-alongside-with-windows-dual-boot/) 

## Setup for Simulation

Note: The following steps assume you are using a linux distro. For Windows users, install a Linux distribution from the Microsoft Store to run the commands in the linux terminal for the following steps. The steps also assume that you have git installed.

#### Work folder PAT, and permissions
1. Create a work folder that will contain your vention repos, example:
```
cd ~ && mkdir vention
```
2. Create a new file `TOKEN.txt` in the "vention" directory 

Ask a colleague for the PAT (personal access token). Copy the PAT inside your `TOKEN.txt` file.

3. Allow for access to private npm packages.
   ```
   sudo apt-get update
   sudo apt-get install npm
   npm login --scope=@ventionco --registry=https://npm.pkg.github.com
   ```
   Enter your github as the username and the PAT as the password. You will also be asked to enter your email, you can use your github or vention email.
   
   (NOTE: As of 2021-10-22, it is known that this setup will work with node v12.0.0 and npm v6.9.0 but won't work with certain other versions. Use other versions at your own risk)

#### Set up vention_assembler
 
1. Clone `vention_assembler` into your work folder
   ```
   cd ~/vention && git clone https://github.com/VentionCo/vention_assembler.git
   ```

2. Initiate the git submodule vse and make a build for sym linking it when starting the `vention_rails` Docker container
   ```
   cd ~/vention/vention_assembler/client
   git submodule init
   git submodule update
   npm i && npm run dev
   ```

#### Set up vention_rails
1. Install Docker ([Ubuntu](https://docs.docker.com/engine/install/ubuntu/) | [Windows](https://andrewlock.net/installing-docker-desktop-for-windows/)).
2. Clone `vention_rails_docker` into your work folder
   ```
   cd ~/vention && git clone https://github.com/VentionCo/vention_rails_docker.git
   ```
3. Ask a coworker for an `application.yml` file and put it in your `/vention_rails_docker/config` folder. Be sure that you have the following under `development`:
   ```
   RAILS_VENTION_DATABASE_HOST: localhost
   RAILS_VENTION_DATABASE_PASSWORD: password
   RAILS_VENTION_DATABASE_PORT: 5432
   RAILS_VENTION_DATABASE_USER: rails-vention
   ```

4. Set the permission of docker.sock to read and write
   ```
   sudo chmod 666 /var/run/docker.sock
   ```

5. Initialize the rails database and server
   ```
   ./docker/run.sh new stack
   ./docker/run.sh new run ~/vention/TOKEN.txt
   ```
6. Update and start the rails server
   ```
   ./docker/run.sh start_run_with_host_assembler <path to assembler/client/dist> 6g
   ```
   eg. for `<path to assembler/client/dist>` above: `/home/USER/vention/vention_assembler/client/dist`
   
   You should run this command every day to ensure that you are keeping your database migrated. If you go too long without doing this, your database may break and you will need to re-install the rails server again which will cause you to lose your data.

#### Set up vention_ros (Optional)
1. Clone `vention_ros` into your work folder
   ```
   cd ~/vention && git clone git@github.com:VentionCo/vention_ros.git
   ```
2. Docker login
      ```
      cd ~/vention/vention_ros
      cat ~/vention/TOKEN.txt | docker login https://docker.pkg.github.com -u USERNAME --password-stdin
      ```
3. Pull the Docker image from GitHub
      ```sh
      docker pull docker.pkg.github.com/ventionco/vention_ros/image:latest
      ```
4. Give a tag to the Docker image
      ```sh
      docker tag docker.pkg.github.com/ventionco/vention_ros/image melodic-image
   ```
5. Set up docker-multi-instance-run-server
    1. Clone `docker-multi-instance-run-server` and start the server
        ```sh
        docker-multi-instance-run-server$ git clone https://github.com/VentionCo/docker-multi-instance-run-server && cd docker-multi-instance-run-server && npm i && npm start
        ```

#### Launch MachineBuilder
1. Start the rails server: 
```
cd vention/vention_rails_docker/
./docker/run.sh start_run_with_host_assembler <path to assembler/client/dist>
```
1. Run the assembler code to see the updated app in the browser: 
```
cd vention/vention_assembler/client/
npm run dev
```
1. (If using MotionEditor)
    - (If using multiple instances) `docker-multi-instance-run-server$ npm start`
    - (If using a single instance) `docker run -ti -p 9091:9091 melodic-image zsh`
    - once inside the container, `bash ./launch_sim.sh`
1. In a web browser, nagivate to `localhost:3000`
1. Sign in with
    - username: `qatester@vention.cc`
    - password: `password`

#### Finishing up configuring MachineBuilder

1. navigate to http://localhost:3000/site_configs
2. in the value of the PART_DRAWINGS key, paste the content of https://github.com/VentionCo/vention_ros/wiki/Configurations

#### Using local instance of mm-execution-engine (if you need to make changes to mm-execution-engine or run a different branch)
If you want to use the local instance of the `mm-execution-engine` you need to have a `.env` file in `vention_assembler/client` with the line
```
EXECUTION_ENGINE_HOST=http://localhost:3100
```
You will also need to clone the `mm-execution-engine` repository to your work folder 
```
cd ~/vention && git clone https://github.com/VentionCo/mm-execution-engine.git
```

and run the following commands in a terminal window from the `mm-execution-engine` directory
```
cd ~/vention/mm-execution-engine
npm i
npm run simulate-cad
```

#### Using local instance of ROS (optional)
If you want to use local instances of the ros docker instead of the one on the cloud you need to have a `.env` file in `vention_assembler/client` with the line
```
VENTION_ROS_ENV=development
```

## Deployment (optional)

### docker-multi-instance-run-server
Currently runs on a AWS EC2 instance used for the assembly instructions
```
pm2 start npm --name "ros-docker-multi-instance-run-server" -- start
```

## Details (optional)

- ROS server that serves the following client (through a [rosbridge](http://wiki.ros.org/rosbridge_suite) server):
  - [robot-motion-simulation-apis](https://github.com/VentionCo/robot-motion-simulation-apis)
- Currently the ROS server only works for the robot types in [here](https://github.com/VentionCo/vention_ros/blob/robot-simulation/melodic/workspace/src/launcher/launch/simulation.launch) in a [Melodic](http://wiki.ros.org/melodic) environment.
- Please refer to the [Wiki](https://github.com/VentionCo/vention_ros/wiki) for more info on ROS and specifics to this project.

