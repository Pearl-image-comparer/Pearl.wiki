[Memcached] is used for caching satellite images. You have to have it running in the background in order for caching to work. The easiest way to get up and running is by using Docker. You can do it with this command: `docker run --publish 11211:11211 memcached:latest`.

It may be possible to use something like Redis in the future. Thanks to [keyv](https://keyv.org/) it is easy to switch the caching backend. Currently though it is using [memcached] which is non-persistent in-memory cache.

[memcached]: https://memcached.org/