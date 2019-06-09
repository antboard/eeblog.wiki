# db支持uuid

mysql一般喜欢用bigint20, 但是在分布式环境下需要一个独立的唯一id生成器保证不冲突.小型公司无所谓,中型公司就会发现瓶颈.
选择pg的好处就是直接用uuid, 简单粗暴.

这里需要执行下面的sql启用uuid扩散.
create extension "uuid-ossp"
然后执行这个语句判断插件正常就可以了.
select uuid_generate_v4()

# golang uuid

uuid虽然是个数据库的类型,但是对应golang是一个string. 所以可以用golang的uuid工具来生成.因为有xorm,暂时先不使用pgsql的高级属性.