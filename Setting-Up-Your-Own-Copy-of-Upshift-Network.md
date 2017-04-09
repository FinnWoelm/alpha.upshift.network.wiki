# Forking Upshift Network

> Helpful hint: https://help.github.com/articles/fork-a-repo/

**Using Github:**

1. Fork the Upshift.Network repository by clicking the fork button 
1. _Optional: Rename the forked repository according to your taste_
1. Clone the forked repository to your computer
1. Add the upstream remote:  
`git remote add upstream git@github.com:UpshiftNetwork/upshift.network.git`
1. Track only the master and development branch:  
`git remote set-branches upstream master development`

**Using Git:** (necessary when you already have a forked copy in a repo)

1. Set up a new Git repository (eg: git@github.com:me/my-new-repo)
1. Fork the Upshift.Network repository by running  
`git clone git@github.com:UpshiftNetwork/upshift.network`
1. _Optional: Rename the forked repository according to your taste:  
`mv upshift.network new_name`_
1. Enter the new directory `cd upshift.network` (or whatever the new_name is)
1. _Optional: Get rid of existing tags:  
`git tag | xargs git tag -d`_
1. _Optional: Create a development branch:  
`git checkout -b development`_
1. Set the remote URL to your new repository:  
`git remote set-url origin git@github.com:me/my-new-repo.git`
1. Push your repository:  
`git push --all origin`
1. Add the upstream remote:  
`git remote add upstream git@github.com:UpshiftNetwork/upshift.network.git`
1. Track only the master branch:  
`git remote set-branches upstream master`

# Setting Up Upshift Network

1. Run `bundle install`
1. Set up environment variables in `config/application.yml`
1. Set the appropriate settings in `config/database.yml`
1. Run `rake db:setup`
1. _Optional: Modify readme according to your needs_
1. _Optional: [Set up Travis CI testing](https://travis-ci.org/)_
  1. Modify the following lines in `.travis.yml` with the name of your test database:

    ~~~
    before_script:
      - psql -c 'create database name_of_your_test_database;' -U postgres
    ~~~
1. _Optional: [Set up a version badge](https://badge.fury.io/for/gh/)_
1. _Optional: Set up `.rspec` according to your needs_

  ~~~
  --color
  --require spec_helper
  --format documentation
  ~~~
1. _Optional: Set up branch protection for `master` and `development`_

# Setting up your VPS

1. Create a 512MB VPS on DigitalOcean
1. Log in to your new machine
1. Add user deploy:  
`adduser deploy`
1. Add user deploy to sudo group:  
`gpasswd -a deploy sudo`
1. Choose a secure password and store savely
1. Disable root login:

  ~~~
  sudo nano /etc/ssh/sshd_config
  # change from yes to no
  PermitRootLogin no
  ~~~
1. Create a local SSH key:  
`ssh-keygen`
1. Copy the SSH key to the server:  
`ssh-copy-id deploy@SERVER_IP_ADDRESS`
1. Disable password-based logins for deploy:

  ~~~
  sudo nano /etc/ssh/sshd_config
  # change from yes to no
  PasswordAuthentication no
  ~~~
1. Restart SSH Service:  
`sudo service ssh restart`
1. [Follow the instructions about deploying Rails on DigitalOcean](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma)
1. Create the production database:  

  ~~~
  sudo su postgres
  psql
  CREATE DATABASE %%DB_NAME%%;
  \qexi
  ~~~

1. Install NodeJS on VPS:  
`sudo apt-get install nodejs`
1. Change PostgreSQL authentication method:  

  ~~~
  sudo nano /etc/postgresql/9.5/main/pg_hba.conf
  # change from 'trust' to 'md5'
  # "local" is for Unix domain socket connections only
  local   all             all                                     md5
  sudo service postgresql restart
  ~~~

# Deploying Upshift Network

1. Run the prepare for deploy script:

  ~~~
  chmod +x init/prepare-for-deploy.sh
  init/prepare-for-deploy.sh
  ~~~
1. Run the deploy script:

  ~~~
  bundle exec cap production setup
  cap production deploy:initial
  ~~~

1. And on your server:

  ~~~
  sudo rm /etc/nginx/sites-enabled/default
  sudo ln -nfs "/home/deploy/apps/%%APP_NAME%%/current/config/nginx.conf" "/etc/nginx/sites-enabled/%%APP_NAME%%"
  sudo service nginx restart
  ~~~


# Fetching Updates

1. Run `git fetch --no-tags` to get the latest changes from Upshift Network
1. Merge latest changes into development:

  ~~~
  git checkout development
  git merge --no-ff upstream/master
  ~~~