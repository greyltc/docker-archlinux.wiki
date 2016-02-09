```
GIT_SSH_COMMAND='ssh -i ~/.ssh/id_rsa_greyltc' git clone git@github.com:greyltc/docker-archlinux.git
cd docker-archlinux
./buildme.sh &> buildme.log
git add .
git commit -m "$(date): bump to latest Arch Linux"
GIT_SSH_COMMAND='ssh -i ~/.ssh/id_rsa_greyltc' git push -u origin master
git tag -a $(date -I) -m "$(date) snapshot" && GIT_SSH_COMMAND='ssh -i ~/.ssh/id_rsa_greyltc' git push --tags
```