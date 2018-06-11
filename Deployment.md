Thanks Heroku for making me do this:

```
heroku config:set NODE_MODULES_CACHE=false
git commit -am 'rebuild' --allow-empty
git push heroku master
heroku config:unset NODE_MODULES_CACHE
```

Taken from: [here](https://coderwall.com/p/jjcpra/clean-heroku-npm-cache)