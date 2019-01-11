By default every created account is Employee from the start. You can make it an Admin by only if you are signed in as Admin as well. To easily (without direct access to database) make account an Admin just run in the root folder console command

    php yii admin/set ID

where ID is database identifier of account to be set (usually first one is `1`).

If you have got direct access to database just choose one of the account (`user` table) and change `role` column value to `2`.