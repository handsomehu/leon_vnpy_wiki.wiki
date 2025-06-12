https://mp.weixin.qq.com/s?__biz=MzIwMzEzMDY2OQ==&mid=2648422379&idx=1&sn=5264803f1256615f80e613e7b633840a&chksm=8f007f611370d692cb24594f754a4c10dbaad384d73a8d6a33fbf75cf19541402e6ccb75e98b&mpshare=1&scene=1&srcid=0612W6FqPYTVD8GipUNY2XtQ&sharer_shareinfo=b4507884e4252dca035f90bb702d48cf&sharer_shareinfo_first=b4507884e4252dca035f90bb702d48cf&exportkey=n_ChQIAhIQZ%2Fl80SPDoCCUxRGjrqewyBL2AQIE97dBBAEAAAAAAKUVLVdVh1YAAAAOpnltbLcz9gKNyK89dVj0uu8JyTYUhVi%2B81w0nJiQ%2BIhtr5HpDLzqnWjFY0b7XD7i%2FKXZu28UadEUvKMACDeQYf1WQATu7k43P6%2B%2BqEUvtaewsn5PRR5C%2BUVQx38e%2FJbWMmbyamx%2FnWCtqOFRqHp4mzHPsw4alaHJ6ZvxLPR3zrb09m2FXSUk%2BVmNMaFP0pxsqnipAnpOjM3o5veCiBxO6vKD2RgHhAgAIcKoscVLC0ruVBUsAabs5qVPq5hDBF9nfElE0x2moPbFx37lKSd1YUUL1xUM4UcSfP4Rc3ZEyw%3D%3D&acctmode=0&pass_ticket=K9p0%2BEbN5u6xRn7Mfj7rLQaPHTI0QAaKmI1S3yUtvDjrlqxX8QqPvo%2B5uX3YPSzj&wx_header=0#rd


Trendchannel交易系统是一种专注于捕捉长期趋势的量化交易模型，其核心机制和特点可总结如下：

一、系统定位与市场应用

‌策略类型‌

属于‌长线趋势跟踪系统‌，通过识别并跟随市场主要趋势获利，持仓周期较长。

‌适用市场‌

主要应用于‌外汇、国债市场‌，也可扩展至多资产类别（如股指、商品期货）。

二、核心交易逻辑

‌趋势通道构建‌

系统基于价格通道界定趋势：

‌上升通道‌：价格高点与低点逐步上移，上轨为阻力线，下轨为支撑线；

‌下降通道‌：价格高点与低点逐步下移，下轨为支撑线，上轨为阻力线。

通道宽度需容纳正常波动，避免频繁假突破。

‌信号触发规则‌

‌突破入场‌：价格突破通道上轨时做多，跌破下轨时做空；

‌通道内反向操作‌：在支撑/阻力位反向交易（需结合其他指标验证）。

三、系统优势与性能

‌历史表现‌

曾入选全球前十程序化交易系统榜单，与Aberration、Golden SX等并列，部分年份收益率超100%27。

‌多市场适配性‌

通过统一规则适配不同市场，减少参数过拟合风险1。

四、进出场逻辑与策略设计

Trendchannel Trading system使用趋势通道的期货交易系统：

趋势通道是一种中长期、通道突破、趋势交易系统。

趋势定义为：上涨、横盘或下跌。

所有计算、趋势及新趋势信号均基于收盘结算价。

趋势通道系统显示构成“趋势通道”的支撑位与阻力位。

交易信号：

交易趋势通道系统是一个简单的收盘后流程。

上涨趋势信号出现： 

若市场收盘价高于横盘趋势的阻力位（RSI > 55）。  

此为买入信号，应在下一交易日开盘时建立多头头寸并持有，直至出现横盘趋势信号。  

新的下跌趋势信号：  

若市场收盘价低于横盘趋势的支撑位（RSI < 45）。

这是卖出信号，应在下一交易日开盘时建立空头头寸，并持有直至出现横盘趋势信号。 

出现新的横盘趋势信号：

当市场收盘价低于上涨趋势的支撑位（RSI < 50），或高于下跌趋势的阻力位（RSI > 50）。

这是平仓当前多头或空头头寸的信号，应在下一交易日开盘时平仓。  

在市场处于横盘趋势期间不持有任何头寸。  

滚动头寸：  

多头和空头头寸应在趋势持续期间持有，并“滚动至下月合约”，直至出现横盘趋势信号。

当远期合约月份基于成交量或未平仓量成为最活跃时，应将头寸滚动至新合约月份。  

这是将当前多头或空头头寸“滚动”至新合约月份的信号。  

总结：简而言之，买入上涨趋势，卖出下跌趋势，并在市场转为横盘时平仓。  

日内价格突破不构成趋势反转信号。

不使用日内止损。  

所有趋势均基于收盘结算价发出信号。  

头寸在下一交易日开盘时“按市价”开仓或平仓。  

五、适用于Multicharts平台源码
Inputs: len(67),PB(4);

Value1=XAverage(close,len);
Value2=Average(AbsValue(c-c[1]),len)*PB;
Value3=Value1+Value2;
Value4=Value1-Value2;

If MarketPosition<1 and close>Value3 then Buy("LE") next bar at market;

If MarketPosition>-1 and close< Value4 then SellShort("SE") next bar at market;

If MarketPosition>0 and close<Value1 then Sell("LX") next bar at market;

If MarketPosition<0 and close>Value1 then BuytoCover("SX") next bar at market;
关注