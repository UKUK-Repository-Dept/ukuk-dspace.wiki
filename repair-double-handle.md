```
psql -c "SELECT handle FROM handle WHERE handle LIKE '______________________%';" | head > problems
```
delete hader an tail
```
for LINE in `cat problems`; do HALF=${LINE:0:18} ; LONG=${LINE:0:35} ; psql -c "DELETE FROM handle WHERE handle='$HALF'; UPDATE handle SET handle = '$HALF' WHERE handle LIKE '$LONG%';" ; done
``` 

