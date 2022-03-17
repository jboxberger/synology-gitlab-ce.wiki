### connect database
```bash
sudo -u gitlab-psql -i bash \
/opt/gitlab/embedded/bin/psql --port 5432 -h /var/opt/gitlab/postgresql -d gitlabhq_production
```
