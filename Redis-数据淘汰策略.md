在redis中，允许用户设置最大内存大小通过redis.conf中的maxmemory这个值来开启内存淘汰功能，在内存限定的情况下是很有用的。
设置最大内存的大小可以保证redis对外提供稳健服务。
redis内存数据集大小到一定大小的时候，就会实行数据淘汰策略。redis提供6种数据淘汰策略通过maxmemory-policy设置策略：
1、volatitle-lru :从已设置过期时间的数据集（server.db[i].expires）中挑选最近最少使用的数据淘汰
2、volatitle-ttl :从已设置过期时间的数据集（server.db[i].expires）中挑选出将要过期的数据淘汰
3、volatitle-random:从已设置过期时间的数据集（server.db[i].expires）中任意选择数据淘汰
4、allkeys-lru:从数据集（server.db[i].dic）中挑选最近最少使用的数据淘汰
5、allkeys-lru:从数据集（server.db[i].dic）中任意选择数据淘汰
6、no-envition:(驱逐)：禁止数据驱逐，redis 确定驱逐某个键值对后，会删除这个数据并将这个数据变更消息发布到本地（AOF）持久化
