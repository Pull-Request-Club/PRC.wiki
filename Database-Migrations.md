We are going to use Sqitch for database migrations. [See here](https://sqitch.org/docs/manual/sqitchtutorial-sqlite/) for a quick tutorial.

## Initial setup

- Run

    sqitch config --user engine.sqlite.client `which sqlite3`
    sqitch config --user user.name "`git config user.name`"
    sqitch config --user user.email "`git config user.email`"

Note that these will be stored in your `~/.sqitch/sqitch.conf`. Your name and email will be publicly visible in `sqitch.plan` of our repository when you submit a migration.

## Adding a new migration

- `cd` into `sqitch/` folder
- Run following

    sqitch add YYYYMMDD-explanatory-name -n "A longer explanation"

Replace `YYYYMMDD` with date, `explanatory-name` with something short that explains what this migration is about, and `A longer explanation` with whatever comment you want to add.

- Put your deploy query to deploy file between `BEGIN` and `COMMIT`.
- Put your revert query to revert file between `BEGIN` and `COMMIT`.

WIP.

