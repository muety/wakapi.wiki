For quite a while, Wakapi didn't define foreign key constraints on database tables and then [introduced](https://github.com/muety/wakapi/blob/master/migrations/20201106_migration_cascade_constraints.go) them retroactively. While this works well for MySQL and Postgres, it [can't easily be done](https://stackoverflow.com/questions/1884787/how-do-i-drop-a-constraint-from-a-sqlite-3-6-21-table/1884893#1884893) for SQLite databases. Foreign key constraints are not strictly necessary for Wakapi to function, however, a couple of issues ([#177](https://github.com/muety/wakapi/issues/177), [#277](https://github.com/muety/wakapi/issues/277), [#210](https://github.com/muety/wakapi/issues/210), [#99](https://github.com/muety/wakapi/issues/99)) arose from this and a [few](https://github.com/muety/wakapi/blob/485dfe2888e4576c3d36b412698d637f605c4f56/migrations/20201106_migration_cascade_constraints.go#L21) [hacks](https://github.com/muety/wakapi/blob/485dfe2888e4576c3d36b412698d637f605c4f56/main.go#L121) were introduced. To retroactively enable your already existing SQLite database for foreign keys constraint checking and make proper use of [cascading deletes](https://github.com/muety/wakapi/blob/485dfe2888e4576c3d36b412698d637f605c4f56/models/summary.go#L28), the easiest way is to let Wakapi create a new database and then copy over your old data.

**Step 1:** Make sure you're on Wakapi version 1.30.2 or higher

**Step 2:** Install [SQLite3](https://github.com/muety/wakapi/blob/485dfe2888e4576c3d36b412698d637f605c4f56/models/summary.go#L28)
```bash
# Debian, Ubuntu, ...:
sudo apt install sqlite3

# Fedora, RHEL
sudo dnf install sqlite
```

**Step 3:** Dump your old data
```bash
sqlite3 wakapi_db.db .dump | \
  sed -e 's/^CREATE.*//' | \
  sed -e 's/^INSERT INTO key_string_values.*//' | \
  sed '/^[[:space:]]*$/d' | \
  sed -e 's/^PRAGMA foreign_keys=OFF;/PRAGMA foreign_keys=ON;/' \
  > /tmp/wakapi_dump.sql
```

**Step 4:** Delete (rename) old database
```bash
mv wakapi_db.db wakapi_db.backup.db
```

**Step 5:** Restart Wakapi, let it automatically create a new database and stop it again

**Step 6:** Import the old data
```bash
sqlite3 wakapi_db.db < /tmp/wakapi_dump.sql
```