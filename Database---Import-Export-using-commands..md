## Command to export
`mysqldump -u [username] -p [database-you-want-to-dump] > [path-to-place-data-dump]`

### Example
```bash
$ mysqldump -u root -p duti_blog > sql/2018_11_18-full-db-dump.sql
```
## Command to import
`mysql -u [username] -p [database-you-want-to-update] < [path-to-get-data-dump]`

### Example
```bash
$ mysql -u root -p duti_blog < sql/2018_11_18-full-db-dump.sql
```
#WARNING The import command removes any previous settings or values ! use w caution when importing or backup your data !
