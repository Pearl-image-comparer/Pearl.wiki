[Memcached] is used for caching satellite images. You have to have it running in the background in order for caching to work. The easiest way to get up and running is by using Docker. You can do it with this command: `docker run --publish 11211:11211 memcached:latest`. Do not use any username or password for the cache, you only need to expose it on port 11211 for everything to work. You may also configure the host by putting the following in your `.env` file:
```env
MEMCACHE_HOST="localhost:11211"
```

It may be possible to use something like Redis in the future. Thanks to [keyv](https://keyv.org/) it is easy to switch the caching backend. Currently though it is using [memcached] which is non-persistent in-memory cache.

[memcached]: https://memcached.org/