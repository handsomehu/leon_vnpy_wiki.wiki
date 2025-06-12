【zz我爱程序化】
一,简介

DCS II 是全球知名的程序化交易模型之一，在2020年《Futures Truth Magazine》发布的交易系统排名中位列前三，年收益率超过200%。它通过量化分析和技术手段捕捉市场机会，实现高效交易决策，是当前金融市场的主流策略之一。

二,源码与注释(适用于multicharts平台程式码)[多单进场与出场]

Input: CCILen(30), AvgLen(5), HiLoLen(9), EntryBar(4);//四个参数声明
Vars: AvgCCI(0), BSetup(False), SSetup(False), TrailStop(0);//四个变量声明

AvgCCI = Average(CCI(CCILen), AvgLen);//计算CCI的移动平均
BSetup = AvgCCI Crosses Above -100;//买入条件
SSetup = AvgCCI Crosses Below 100;//卖出条件

{多单进场条件:CCI平均大于-100,买入条件是在4个bar范围内}
IF AvgCCI > -100 AND MRO(BSetup, EntryBar, 1) <> -1 Then Buy Next Bar at Highest(High, HiLoLen)[1] + 1 Point Stop;

{计算最低价 并用于平多语句中,跟踪出场:持仓为买单,最高价大于前9天的最高价}
IF MarketPosition = 1 AND High > Highest(High, HiLoLen)[1] Then Begin //创新高后
 IF TrailStop > 1 Then TrailStop = TrailStop - 1;//如果跟踪出场大于1,则跟踪出场周期自动减1
End;

{进场后当根bar重置跟踪出场} IF BarsSinceEntry = 0 Then TrailStop = HiLoLen;//重置为9

{出场语句}
sell Next Bar at Lowest(Low, TrailStop) - 1 Point Stop; //按上面计算的跟踪出场周期的最低价出场多单
