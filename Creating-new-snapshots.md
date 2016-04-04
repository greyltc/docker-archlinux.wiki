```
git clone git@github.com:greyltc/docker-archlinux.git
cd docker-archlinux
./buildme.sh |& tee buildme.log
git add .
git commit -m "$(date): bump to latest Arch Linux"
git push -u origin master
git tag -a $(date -I) -m "$(date) snapshot" && git push --tags
```