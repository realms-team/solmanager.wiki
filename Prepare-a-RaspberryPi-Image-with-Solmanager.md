Use the Ansible recipe: https://gist.github.com/keomabrun/5b428d483e2b6914c6cfc5e4285eae7a

or manually:
```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install screen vim supervisor fail2ban openvpn  git libssl-dev libffi-dev python-openssl python-bottle python-pip python-serial -y

git clone https://github.com/realms-team/solmanager/
cd solmanager
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag
sudo pip install -r requirements.txt

cd
git clone https://github.com/realms-team/sol/
cd sol
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag
sudo pip install -r requirements.txt

cd
git clone https://github.com/dustcloud/smartmeshsdk
cd smartmeshsdk
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag

sudo dpkg-reconfigure locales
```

Then:
- change default password for user 'pi' to something complicated (`$passwd`)
- place ssh public keys in `/home/pi/.ssh/authorized_keys`
- disable authentication by password (`/etc/ssh/sshd_config` -> `PasswordAuthentication no`)
- change ssh port to 2210 (`/etc/ssh/sshd_config`)