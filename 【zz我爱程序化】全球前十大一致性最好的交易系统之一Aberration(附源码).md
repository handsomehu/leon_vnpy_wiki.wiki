https://mp.weixin.qq.com/s?__biz=MzIwMzEzMDY2OQ==&mid=2648422363&idx=1&sn=c74f6e9717f49441d2fad1c35c283eeb&chksm=8fab98c637a04ab84261ba52e4c1c1e4d9778810edaa4721cb4002debddf4830ab16fe374488&mpshare=1&scene=1&srcid=06123pR83Hv8IBsPzzkptEh3&sharer_shareinfo=a99716e623e187e5a8ab13f7dc9c5556&sharer_shareinfo_first=a99716e623e187e5a8ab13f7dc9c5556&exportkey=n_ChQIAhIQmMEXNUY6QxAo8r7unBSxbRL2AQIE97dBBAEAAAAAAH8mFbonSWYAAAAOpnltbLcz9gKNyK89dVj0PQAoSIt024rXWoKE4l1CJx7PxW8gvcknxavHClMy6BmlIYiUkS4p7AjnUPa1ya1QWRp%2FHMj8unhjE4dD%2BX12acjE%2B3MS4Vkx9SE8wdNyTZJ5wesKDqQ0AdyLZRQeQ3AS5eRZrWV9OqORFpGlEvwFcvGho%2BnkppvprHQKuuSz%2BnfgI5S6Q1ZDBRPCRIoegaYqR%2Bd4gxfn2oiMkjjM%2Bv6b26w9FLMjd8OaoymF4DY2CNxpJ12b7YV8LL5RS%2FvaDDhdTBpbIS1PTMPkf9MWFP7mQQ%3D%3D&acctmode=0&pass_ticket=InP6DvijLc2sijGPRfLlJh7yy1QSXRKLmoQmJAFoKHZkcb6K%2FMnm2xJieQ53%2BPlR&wx_header=0#rd


什么是Aberration策略？

Aberration 交易系统由Keith Fitschen 于 1986  年发明，1993  年Keith Fitschen 将该系统商业化发布在 Future Trust 杂志上，有趣的是Keith并不是交易员出生，他在美国空军服役超过20年，专攻武器的导航系统，在时间序列数据的处理上有深厚的功力。自发布之日起，该系统业绩一直名列前茅，在1997 年、2001 年、2005 年已发布交易系统的业绩排名中该系统 均排第一，并曾创下多年收益100%以上的记录。该交易系统的特点是同时交易在8 种不同的品种上，包括谷物、肉类、金属、能源、外汇、金融以及股指期货等。

Aberration交易系统的交易频率常常是每年交易某一品种3-4  次，60%的时间都持有仓位，平均每笔交易持仓 60  天。它通过长线交易捕捉趋势来获取巨额利润。那它如何来弥补亏损呢？因为它同时交易在多个不相关的市场， 当某一品种损失时，另一品种可能获利。在一年的时间里，总是有某一种或者多种品种能获得巨额利润。这些大的利润弥补了那些没趋势市场的小额亏损。Aberration交易系统对资金进行组合管理，因此可以接受比较大的资金量。

Image
策略基本原理

上下轨的确定

Aberration由三条通道线组成，其中中轨为一定周期的移动平均线（Ma），上下轨为中轨的基础上上下加减一定的价格标准差（Std）。

具体计算过程如下：（策略源码在文章最后）

计算中轨：周期为length的平均移动线

计算标准差： 标准差K

设置参数：p

计算上轨：上轨 = 中轨+ p*K

计算下轨：下轨 = 中轨-p*K

源码：
	////////////////////////////////////////////////////////////Abberration交易系统////////////////////////////////////////////////////
  	//声明四个变量
	double price, ma, upperband, lowerband;
	price = closerefFC(sPeriod, sInst, 0);//获得最新收盘价数据
ma = averageFC(sPeriod, sInst, "close", length);//求length周期收盘价平均
	upperband = ma + 2 * StandardDevFC(sPeriod, sInst, length);//收盘价length周期的标准差乘2 加到均线上面形成上轨
	lowerband = ma - 2 * StandardDevFC(sPeriod, sInst, length);//均线减收盘价leng周期标准差乘2，形成下轨

	string print = "  Abberration交易系统最新均线值值为：" + to_string(ma) + "  最新上轨值为：" + to_string(upperband) + " 最新下轨值为：" + to_string(lowerband);
	InsertLog(print);
//设计自动交易系统（遵循先平仓后开仓基本原则）
	//出场以价格上穿均线或下穿均线做为出场条件
	//(1)平仓情况
if (MarketPosition == 1 and price < ma)Sell(lots, "跌破均线多单出场！");
if (MarketPosition == -1 and price > ma)BuytoCover(lots, "上穿均线空单出场！");
//(2)进场情况
if (MarketPosition == 0 and price > upperband)Buy(lots, "最新价突破上沿开仓做多！");
if (MarketPosition == 0 and price < lowerband)SellShort(lots, "最新价跌破下沿开仓做空!");
////////////////////////////////////////////////////////////Abberration交易系统////////////////////////////////////////////////////
关注