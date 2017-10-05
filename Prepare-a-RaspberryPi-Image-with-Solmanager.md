```
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install screen vim supervisor fail2ban openvpn libffi-dev git

git clone https://github.com/realms-team/solmanager/
cd solmanager
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag

cd
git clone https://github.com/realms-team/sol/
cd sol
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag

cd
git clone https://github.com/dustcloud/smartmeshsdk
cd smartmeshsdk
git fetch --tags
latestTag=$(git describe --tags `git rev-list --tags --max-count=1`)
git checkout $latestTag

sudo dpkg-reconfigure locales
```
