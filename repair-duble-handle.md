```
SELECT * FROM handle WHERE handle LIKE '______________________%';
psql -c "UPDATE handle SET handle='20.500.11956/89162' WHERE handle LIKE '20.500.11956/8916220.500.11956/89162';"
DELETE FROM handle WHERE handle=$SHORT;
LINE=" 20.500.11956/8930320.500.11956/89303" ; HALF=${LINE:1:17} ; LONG=${LINE:1:35} ; psql -c "UPDATE handle SET handle = '$HALF' WHERE handle LIKE '$LONG%';"
```

