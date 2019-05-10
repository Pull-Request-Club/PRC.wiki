# Add new column

    alter table user add column assignment_level integer not null default 0;

where `user` is the table name, and `assignment_level` is the new column.

# Drop a column

It's not as easy to rename or drop a column, as sqlite3 doesn't implement "alter table drop column". Follow below to make sure you don't lose data.

1. Rename your table to something else.

        alter table user rename to temp_user;

1. Create your table from scratch.

        create table user if not exists ( ...... );

1. Copy data back from old table (named something else now).

        insert into user (column1, column2, column3 )
          select column1, column2, column3 from temp_user;

1. Drop old table (something else).

        drop table temp_user;