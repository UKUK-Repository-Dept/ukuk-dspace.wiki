```
psql -c "SELECT handle FROM handle WHERE handle LIKE '______________________%';" | head > problems
LINE=" 20.500.11956/8930320.500.11956/89303" ; HALF=${LINE:1:17} ; LONG=${LINE:1:35} ; psql -c "DELETE FROM handle WHERE handle='$HALF'; UPDATE handle SET handle = '$HALF' WHERE handle LIKE '$LONG%';"
for LINE in `cat problems`; do HALF=${LINE:0:17} ; LONG=${LINE:0:35} ; psql -c "DELETE FROM handle WHERE handle='$HALF'; UPDATE handle SET handle = '$HALF' WHERE handle LIKE '$LONG%';" ; done
``` 

