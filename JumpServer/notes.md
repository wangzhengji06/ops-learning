## Installation Method

Usually just use docker compose, because it has many counterparts. It is worth noticing that it is best if it has 8gb of memoery.

You can use docker compose to connect to mysql and redis if you need.

## Jump server account management.

Jump server has ansible installed, therefore it can automatically create account on server.

You need to provde the root account and the dev account that you want to use for person to connect to different servers.

There are two accounts system in play here.

1. The jumpserver's created user account.
2. The system account: root(used for ansible creation etc) / dev / test

If you press automatic push, the jump server will automatically create the account for you.

You need to create the template
