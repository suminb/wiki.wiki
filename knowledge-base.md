# Knowledge Base

## Docker

Run a shell in an interactive mode.

    docker exec -it $(container) /bin/bash

## PostgreSQL

### Show timing

    => \timing
    Timing is on.

### Show tables containing `<keyword>`

```sql
SELECT * FROM information_schema.tables WHERE column_name LIKE '%<keyword>%'
```

### Show columns containing `<keyword>`

NOTE: There are a large number of columns.

```sql
SELECT table_catalog, table_schema, table_name, column_name FROM information_schema.columns WHERE column_name LIKE '%<keyword>%'
```

## Git

Overwrite author/committer name/email for all changesets.

```
git filter-branch -f --env-filter \
"GIT_AUTHOR_NAME='Author Name'; GIT_AUTHOR_EMAIL='author@gmail.com'; \
GIT_COMMITTER_NAME='Committer Name'; GIT_COMMITTER_EMAIL='committer@gmail.com';" HEAD
```

Display unicode characters when `git status` command is issued. Refer [this page](https://stackoverflow.com/questions/34549040/git-not-displaying-unicode-file-names) for more details.

```
git config --global core.quotePath false
```

## Vim

![vim-shortcuts](https://user-images.githubusercontent.com/136119/38878309-9b89c1ec-429b-11e8-985f-08003a3a5477.png)

## GitLab

### Run

```
docker run --detach \
    --hostname localhost \
    --publish 8443:443 --publish 8080:80 --publish 2222:22 \
    --name gitlab \
    --restart always \
    --volume $HOME/gitlab/config:/etc/gitlab \
    --volume $HOME/gitlab/logs:/var/log/gitlab \
    --volume $HOME/gitlab/data:/var/opt/gitlab \
    gitlab/gitlab-ee:latest
```

### Troubleshootings

If this container fails to start due to permission problems try to fix it by executing:

    docker exec -it gitlab update-permissions
    docker restart gitlab

### Backup (Docker-specific)

A full documentation can be found on: https://docs.gitlab.com/ee/raketasks/backup_restore.html

The `gitlab` directory can be archived to be transferred to another host, and it should be able to run GitLab on the directory, assuming the new host is running the exactly identical version of GitLab.

### Backup (general solution)

If GitLab is running within a Docker container, a backup can be generated as follows:

    docker exec -t gitlab gitlab-rake gitlab:backup:create

Then the backup file will be placed under `gitlab/data/backups` directory. For example,

    gitlab/data/backups/1526745693_2018_05_19_10.6.4-ee_gitlab_backup.tar

Copy this file to the target host, and place it under `gitlab/data/backups`. Note that the target host is expected to have the exactly identical version of GitLab installed.

Stop the processes that are connected to the database. Leave the rest of GitLab running:

    docker exec -t gitlab gitlab-ctl stop unicorn
    docker exec -t gitlab gitlab-ctl stop sidekiq
    # verify
    docker exec -t gitlab gitlab-ctl status

Once GitLab is stopped, the backup can be restored:

    docker exec -t gitlab gitlab-rake gitlab:backup:restore BACKUP=1526745693_2018_05_19_10.6.4-ee

The final step is to restart and check:

    docker exec -t gitlab gitlab-ctl restart
    docker exec -t gitlab gitlab-rake gitlab:check SANITIZE=true

## Lock Screen in Mac

~~http://www.macyourself.com/2013/01/27/how-to-lock-your-mac-screen-with-a-keyboard-shortcut/~~

This is no longer necessary, as `⌃⌘Q` will do the job.

## Rescuing Display From Resolution Despair

In macOS 10.13, it appears that it remembers resolution settings (including frequency settings) for each combination of screens. It remembers separate sets of settings for a MacBook screen only, for an external screen only, and for both of a MacBook screen and an external screen. One time, I was using an external screen only and set the frequency to 100Hz which is apparently unsupported by the screen. As a consequence, the screen went off and never came back. The built-in MacBook screen came in rescue, but I wanted to keep my MacBook closed when hooked up to the external screen. Luckily, there is a workaround for this issue (essentially resetting all resolution settings):

https://www.cnet.com/news/rescuing-your-display-from-resolution-despair-under-mac-os-x/

## Other

- [HTML/CSS Gradient Background](knowledge-base-gradient-background)
