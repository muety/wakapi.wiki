Wakapi supports different database management systems (DBMS), including MySQL, Postgres and SQLite. You may have started out with SQLite for simplicity, but want to migrate to a standalone database as your instance grows (or [vice versa](https://github.com/muety/wakapi/issues/837). 

The most convenient way (even though probably not necessarily the _fastest_) to accomplish this is [`dbmigrate.go`](https://github.com/muety/wakapi/blob/master/scripts/dbmigrate.go).

First, you'll need to create a config file, e.g. `migrate.yml`:
```yaml
with_key_values: true
with_users: true
with_leaderboard: false
with_language_mappings: true
with_aliases: true
with_summaries: false
with_durations: false
with_heartbeats: true
with_project_labels: true
users:
    # optional, if not set, all users will be migrated
    - user1
    - user2
```

Then, run (you'll need Go for this):

```bash
go run dbmigrate.go -config migrate.yml
```

## Troubleshooting
When migrating to a Postgres database, you likely will need to update the sequence number for the `heartbeats` table, which you can achieve by running the following SQL command:

```sql
SELECT MAX(id) + 1 AS number_to_enter FROM heartbeats;
```

Followed by the below command where you replace `<OUTPUT>` with the number that has just been output.

```sql
ALTER SEQUENCE heartbeats_id_seq RESTART WITH <OUTPUT>;
```