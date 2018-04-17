SB Public Wiki
==============

Let's see how far we can go with this...

Knowledge Base
--------------

### Docker

Run a shell in an interactive mode.

    docker exec -it $(container) /bin/bash

### Git

Overwrite author/committer name/email for all changesets.

```
git filter-branch -f --env-filter \
"GIT_AUTHOR_NAME='Author Name'; GIT_AUTHOR_EMAIL='author@gmail.com'; \
GIT_COMMITTER_NAME='Committer Name'; GIT_COMMITTER_EMAIL='committer@gmail.com';" HEAD
```