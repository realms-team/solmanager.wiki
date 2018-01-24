## Ansible Install
Install and configure [Ansible](https://www.ansible.com/) with a host called `raspberry` and then:
```
wget https://gist.github.com/keomabrun/5b428d483e2b6914c6cfc5e4285eae7a
ansible-playbook solmanager.yml 
```

## SH install
```
wget https://gist.github.com/keomabrun/03345c27f8db15fc6669679543fbd3cb
chmod +x solmanager_install.sh
./solmanager_install.sh
```

## Manual Install:
```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install screen vim supervisor fail2ban openvpn  git libssl-dev libffi-dev python-openssl python-bottle python-pip python-serial -y

# solmanager configuration
git clone https://github.com/realms-team/solmanager/
cd solmanager
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag
sudo pip install -r requirements.txt
openssl genrsa -out solmanager.ppk 1024
openssl req -new -x509 -key solmanager.ppk -out solmanager.cert -days 1825 -subj "/C=US/ST=CAL/L=Berkeley/O=University/OU=Realms/CN=raspberry"

# sol configuration
cd
git clone https://github.com/realms-team/sol/
cd sol
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag
sudo pip install -r requirements.txt

# smartmeshsdk configuration
cd
git clone https://github.com/dustcloud/smartmeshsdk
cd smartmeshsdk
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag

# supervisor configuration
sudo cp supervisord.conf.sample /etc/supervisor/conf.d/solmanager.conf
sudo sed 's@#SOL_MANAGER_PATH@'"$HOME"\/solmanager'@' -i /etc/supervisor/conf.d/solmanager.conf

# ssh configuration
sudo sed 's/#Port 22/Port 2210/g' -i /etc/ssh/sshd_config
sudo sed 's/#PasswordAuthentication yes/PasswordAuthentication no/g' -i /etc/ssh/sshd_config

```

## Minimal Security
- change default password for user 'pi' to something complicated (`$passwd`)
- place ssh public keys in `/home/pi/.ssh/authorized_keys`
- disable authentication by password (`/etc/ssh/sshd_config` -> `PasswordAuthentication no`)
- change ssh port to 2210 (`/etc/ssh/sshd_config`)