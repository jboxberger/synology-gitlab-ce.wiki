### connect database
```bash
# connect to gitlab container
sudo docker exec -it "<gitlab-container-name>" bash 

# install sudo if not exists
apt update && apt install sudo

# connect db
sudo -u gitlab-psql -i bash
/opt/gitlab/embedded/bin/psql --port 5432 -h /var/opt/gitlab/postgresql -d gitlabhq_production
```
