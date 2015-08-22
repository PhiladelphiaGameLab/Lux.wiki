### Amazon Web Services
1. From a ssh client:
    * Terminal 
    * [online](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo)
    * [PuTTY](http://www.putty.org/)
2. Use the Lux.pem that was distributed via email
3. Connect through the ip: 

		54.209.204.41

4. user name 

		ec2-user

5. total command:
 
		$ ssh -i <path>/Lux.pem ec2-user@54.209.204.41 (ssh cmd line only)


6. After connecting, in the home folder- fork your repo (using your name)

		$ cd /var/www/html/
		$ git clone https://github.com/<username>/Lux.git <firstname>
		$ cd <firstname>
		$ git remote add upstream https://github.com/PhiladelphiaGameLab/Lux.git
		$ git fetch

7. and in order to download latest:

		$ cd <firstname>
		$ git fetch; git merge origin/master;
or 

		$ cd <firstname>
		$ git pull

8. Then compile and execute as normal (g++) is installed


### Setting up Amazon Web Services
* sudo yum update
* sudo yum install -y git 
* sudo yum install -y gcc 
* sudo yum install -y gcc-c++
* sudo yum install -y cmake
* sudo yum install -y lynx
* sudo yum install -y prce-devel

### Install Mongo Simple
* echo -e '[mongodb-org-3.0]\nname=MongoDB Repository\nbaseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.0/x86_64/\ngpgcheck=0\nenabled=1' | sudo tee /etc/yum.repos.d/mongodb-org-3.0.repo
* sudo yum install -y mongodb-org
* sudo service mongod start

### Install/Set-up Apache
* sudo yum install -y httpd
* sudo yum install -y httpd-devel
* sudo service httpd start 

### Install php/Mongoclient
* sudo yum install -y php56w 
* sudo yum install -y php56w-opcache 
* sudo yum install -y php56w-devel 
* sudo yum install -y php56w-common 
* sudo yum install -y openssl-devel 
* sudo yum install -y php56w-pecl-apcu
* sudo pecl install mongo
* echo 'extension=mongo.so' | sudo tee -a /etc/php.ini
* sudo service httpd restart
 
### Install Node.js/npm
* curl --silent --location https://rpm.nodesource.com/setup | bash -
* sudo yum install -y nodejs
* sudo sed -i '/secure_path/ s/$/:usr\/local\/bin/' /etc/sudoers
* sudo npm install express -g // test if npm was installed with nodejs
    * if the above command works without error- skip the next 3
* git clone https://github.com/isaacs/npm.git
* cd npm
* sudo make install
* sudo npm install express -g
* sudo npm install forever -g

### Install Lux
* git clone https://github.com/PhiladelphiaGameLab/Lux.git /var/www/html/
* php /var/www/html/Lux/tests/t_setup.php alpha59 Jake developer

```bash 
# Update System
sudo yum update;

# Add Paths to yum directory
## This should have an arg passed in for the url
echo -e '[mongodb-org-3.0]\nname=MongoDB Repository\nbaseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.0/x86_64/\ngpgcheck=0\nenabled=1' | sudo tee /etc/yum.repos.d/mongodb-org-3.0.repo;

rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm

curl --silent --location https://rpm.nodesource.com/setup | bash -

# Install available yum packages
sudo yum install -y git 
sudo yum install -y gcc 
sudo yum install -y gcc-c++ 
sudo yum install -y cmake 
sudo yum install -y lynx 
sudo yum install -y prce-devel 
sudo yum install -y mongodb-org 
sudo yum install -y httpd httpd-devel 
sudo yum install -y php56w 
sudo yum install -y php56w-opcache 
sudo yum install -y php56w-devel 
sudo yum install -y php56w-common 
sudo yum install -y openssl-devel 
sudo yum install -y php56w-pecl-apcu
sudo yum install -y nodejs
sudo pecl install mongo

# Correct set-up files
echo $'\nextension=mongo.so' | sudo tee -a /etc/php.ini
sudo sed -i '/secure_path/ s/$/:usr\/local\/bin/' /etc/sudoers
sudo sed -i '/display_errors/ s/Off/On/g' /etc/php.ini

# Install npm 
git clone https://github.com/isaacs/npm.git 
cd npm
sudo make install
sudo npm install express -g
sudo npm install forever -g

# Clone Lux directory 
git clone https://github.com/PhiladelphiaGameLab/Lux.git /var/www/html/
php /var/www/html/Lux/tests/t_setup.php alpha59 Jake developer

# Start Services
sudo service mongod start
sudo service httpd start 

```

---

### Install Neo4j
* curl -OL http://dist.neo4j.org/neo4j-community-2.0.3-unix.tar.gz
* tar -zxvf  neo4j-community-2.0.3-unix.tar.gz

### Install curlpp
* git clone https://github.com/datacratic/curlpp.git
* cd curlpp
* cmake CMakeLists.txt

### Install System Boost
* cd /usr/local
* curl -OL http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.gz/download
* tar -zxvf boost_1_55_0.tar.gz
* cd boost_1_55_0
* sudo ./bootstrap.sh
* sudo ./b2 install (repeat until complete)

### Install Mongo
* mkdir mongodb
* cd mongodb
* curl -O http://downloads.mongodb.org/linux/mongodb-linux-x86_64-2.6.1.tgz
* tar -zxvf mongodb-linux-x86_64-2.6.1.tgz
* cd ..
* mkdir data
* cd data
* mkdir db
* cd .. (twice)
* echo 'alias startMongo=/home/ec2-user/mongodb/mongodb-linux-x86_64-2.6.1/bin/mongod --dbpath /home/ec2-user/data/db &' | sudo tee -a .bashrc
* bash
* startMongo

### Install Mongo driver (and c++)
* git clone https://github.com/mongodb/mongo-cxx-driver.git mongo
* cd mongo
* git checkout 26compat
* sudo yum install scons
* cd mongo
* sudo scons install-mongoclient --full --use-system-boost