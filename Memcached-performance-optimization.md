For **unauthorized** users, some `greenplum` and `solr` query responses are being cached using distributed `memcached`.

To use this kind of cache yourself, check `_checkbook_dmemcache_get` and `_checkbook_dmemcache_set` functions.

The cache is disabled if `PHPUNIT_RUNNING` or user is `authorized` or `memcached` could not be reached.

To flush the cache, one of these commands can be used:

`nc localhost 11211 <<< "flush_all"`

OR 

`service memcached restart`

Default expiration time for this cache is set to 15 hours ( 54000 seconds ) because the data does not change during the day, and cache invalidation happens after each nightly ETL.