# Knowledge Base

## Docker

Run a shell in an interactive mode.

    docker exec -it $(container) /bin/bash

## Git

Overwrite author/committer name/email for all changesets.

```
git filter-branch -f --env-filter \
"GIT_AUTHOR_NAME='Author Name'; GIT_AUTHOR_EMAIL='author@gmail.com'; \
GIT_COMMITTER_NAME='Committer Name'; GIT_COMMITTER_EMAIL='committer@gmail.com';" HEAD
```

## Vim

![vim-shortcuts](https://user-images.githubusercontent.com/136119/38878309-9b89c1ec-429b-11e8-985f-08003a3a5477.png)

## GitLab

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

If this container fails to start due to permission problems try to fix it by executing:

    docker exec -it gitlab update-permissions
    docker restart gitlab

If GitLab is running within a Docker container, a backup can be generated as follows:

    docker exec -t gitlab gitlab-rake gitlab:backup:create