# osmose

The following are directions to install osmose on a vagrant box to run locally.  This will only install the backend; instructions for the front end will be provided once that process is proven to be successful.

### Initialize Vagrant Box

This will create an Ubuntu 16.04 virtual machine.  Currently the vagrant provision script is commented out as there are some bugs that have not yet been worked out.

```
Install Vagrant first: https://www.vagrantup.com/downloads.html

Generate an ssh key and add it to your github account: 
https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

vagrant up
vagrant ssh
```

### Install osmose-backend
## Pre-reqs
```
sudo apt-get update
sudo apt-get upgrade -y
```

```
sudo apt-get install -y gettext postgresql postgresql-contrib postgis python2.7 python2.7-dev virtualenv gcc pkg-config libpng-dev libjpeg-dev libfreetype6-dev postgresql-server-dev-all libgeos-dev g++ python-shapely python-dateutil python-imposm-parser python-lockfile python-polib python-poster python-psycopg2 python-shapely python-regex git python-dev python-virtualenv libpq-dev protobuf-compiler libprotobuf-dev apache2 apache2-dev libtokyocabinet-dev

curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash
source ~/.bashrc
nvm install 9
```

## Install Backend
```
cd /usr/local
sudo chown -R ubuntu:ubuntu osmose-backend
cd osmose-backend
```

## Make data results directory
### May have to create same folders substituting ubuntu for vagrant or root as its depends on which user is running osmose
```
mkdir -p data/work/vagrant
mkdir -p data/work/vagrant/cache
```

## Setup Python Virtual-env
```
virtualenv --python=python2.7 osmose-backend-venv

(OR, if on Windows: virtualenv -p /usr/bin/python2.7 --no-site-packages osmose-backend-ven
v --always-copy)

source osmose-backend-venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
deactivate
```

## Install Database
```
sudo su - postgres
createuser osmose
```
# Set your own password
```
psql -c "ALTER ROLE osmose WITH PASSWORD '-osmose-';"
createdb -E UTF8 -T template0 -O osmose osmose
```

# Enable extensions
```
psql -c "CREATE extension hstore; CREATE extension fuzzystrmatch; CREATE extension unaccent; CREATE extension postgis;" osmose
psql -c "GRANT SELECT,UPDATE,DELETE ON TABLE spatial_ref_sys TO osmose;" osmose
psql -c "GRANT SELECT,UPDATE,DELETE,INSERT ON TABLE geometry_columns TO osmose;" osmose

exit

```

# Install Java 8
```
sudo apt install openjdk-8-jre-headless  # requires 'Y'
```

## Configure Backend
### Change Methods to trust
```
sudo vim /etc/postgresql/9.5/main/pg_hba.conf
```

### Restart postgres
```
sudo service postgresql restart
```

# Configure database connection strings in osmose_config.py (OPTIONAL)
```
db_base = osmose # database name
db_user = osmose # database user
db_password = # database password if needed
db_host = # database hostname if needed
```

## Test backend
```
./osmose_run.py -h

Note: if you get this error message: /usr/bin/env: 'python\r': No such file or directory
Then, do this: vi into osmose_run.py and type this :set ff=unix and then save and exit with :wq
```
