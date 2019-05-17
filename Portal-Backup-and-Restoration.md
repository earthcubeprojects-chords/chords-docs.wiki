## Backup

To backup your portal go to your terminal or command line while your portal is running and type

```
python chords_control --backup
```

This will create a backup file with .tar at the end. 


## Restore

If you ever need to restore to one of your old backup version of your CHORDS portal type

```
python chords_control --restore (backup_file.tar)
```

A message will pop up twice asking if it is alright to restore the files. Type 'y' and it will restore your portal from the backup file