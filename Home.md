Welcome to the emergence-backup wiki!

## Reschedule cron

```bash
echo "require('/usr/lib/node_modules/emergence-backup/lib').writeCron(null, null, console.log);" | node
```