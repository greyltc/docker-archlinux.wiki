```
GIT_SSH_COMMAND='ssh -i ~/.ssh/id_rsa_greyltc' git clone --mirror git@github.com:greyltc/docker-archlinux.git
# download the latest BFG .jar from here: https://rtyley.github.io/bfg-repo-cleaner/
java -jar bfg.jar --strip-blobs-bigger-than 10M docker-archlinux.git
cd docker-archlinux.git
git reflog expire --expire=now --all && git gc --prune=now --aggressive
GIT_SSH_COMMAND='ssh -i ~/.ssh/id_rsa_greyltc' git push
```