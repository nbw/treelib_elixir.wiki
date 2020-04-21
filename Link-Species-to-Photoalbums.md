Sometimes flickr changes their system and we lose the connection between species and albums.


run: 
```
heroku run POOL_SIZE=1 iex -S mix

then in iex:

Treelib.Tasks.MissingAlbums.process
```
