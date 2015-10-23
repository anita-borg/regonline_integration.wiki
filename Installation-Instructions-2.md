## One Time Configuration

    # Update package indexes
    sudo apt-get update

    # Python for running the app server
    sudo apt-get install -y python

    # Nginx used to reverse proxy from http port 80 to internal app server
    sudo apt-get install -y nginx

    # Supervisord used to restart processes.
    sudo apt-get install -y supervisor

    # Python libraries
    sudo apt-get install -y install python-pip
    sudo apt-get install -y install python-virtualenv

    # Tools for getting the source code
    sudo apt-get install -y git

    # Get the source code into ./regonline_integration
    git clone https://github.com/digitalmacgyver/regonline_integration.git 

    # Set up local environment for app
    cd regonline_integration
    virtualenv env
    source env/bin/activate
    pip install -r requirements.txt

    # Set up Nginx config based on configuration file in regonline/config/abi.conf
    sudo ln -s /path/to/regonline_integration/config/abi.conf /etc/nginx/sites-enabled/abi.conf

    # Set up supervisor startup script

Edit /path/to/regonline_integration/deployment/supervisor and set APP_DIR to wherever the software is installed, and the USER and GROUP to the user and group of the user who these services will run as.

    sudo ln -s /path/to/regonline_integration/deployment/supervisor /etc/init.d/supervisor
    sudo update-rc.d supervisor defaults

    # Copy password and credential files into regonline_integration/config
    # The app relies on files with these names that Matt Hayward can provide, they give access credentials to our       
    # Mandrill App Mail service, and set up internal app security stuff.
    # For security reasons these are not installed in source control.
    config/mail_password.txt
    config/present_api_key.txt
    config/present_password.txt
    config/present_secret.txt
    config/dataserver_valid_keys.conf

    # Configure syslog logging to go out to Loggly log archiving service.  Ask Matt if you would like access to the logs.
    cd /tmp
    curl -O https://www.loggly.com/install/configure-linux.sh 
    sudo bash configure-linux.sh -a viblio -t 3243b276-c2a0-4235-bdc8-d32d4a0b6edb -u viblio

    # Launch services
    sudo /etc/init.d/supervisor start
    # Restart nginx
    sudo /etc/init.d/nginx restart

##Ongoing Administration:

To update the code to the latest version:

    cd regonline_integration
    sudo /etc/init.d/supervisor stop
    git pull
    sudo /etc/init.d/supervisor start


