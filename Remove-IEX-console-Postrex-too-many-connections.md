**Solution**: kill all the connections using `heroku pg:killall`

You can preview the current connections using a dataclip

```sql
SELECT * FROM pg_stat_activity;
```


Helpful resource:

https://stackoverflow.com/questions/19814740/heroku-postgres-too-many-connections-how-do-i-kill-these-connections