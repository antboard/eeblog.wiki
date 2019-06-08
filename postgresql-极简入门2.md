# 支持uuid

mysql一般喜欢用bigint20, 但是在分布式环境下需要一个独立的唯一id生成器保证不冲突.小型公司无所谓,中型公司就会发现瓶颈.
选择pg的好处就是直接用uuid, 简单粗暴.

这里需要执行下面的sql启用uuid扩散.
create extension "uuid-ossp"
然后执行这个语句判断插件正常就可以了.
select uuid_generate_v4();