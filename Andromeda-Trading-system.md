Leon thought: 挺好的系统，2.5被初始风险就退出不知道是不是好主意。
基本上就是唐奇安通道和凯特那通道的结合，定义了好多退出条件， 蛮不错的。可以参考

Ref ： 公众号我爱程序化

全球前十大一致性最好的交易系统之一：Andromeda Trading system介绍并看懂它的逻辑(最后附源码)
Andromeda：一个完全公开、完全机械化的多商品期货交易系统。经 Futures Truth 测试、验证和跟踪。

Andromeda亮点

完全机械化：100%客观交易系统--没有猜测或主观解释。完全基于简单的数学公式。

完全公开的系统： 没有黑盒子、锁、必要的钥匙、密码或任何此类性质的东西。所有规则和交易逻辑完全公开，并用通俗易懂的英语进行解释。你将知道并理解每一个交易信号背后的逻辑和原因。源代码也完全公开。TradeStation 文件可在 TradeStation 的 Power Editor 中查看。没有任何保留

多种商品系统： 在不同的市场范围内交易获利。相同的系统、相同的规则和价值适用于所有市场。

非优化： 在所有市场中使用完全相同的规则/逻辑和参数值。无曲线拟合。样本外测试结果与样本内测试结果一致。

系统简单，规则简单，参数少。这增加了稳健性的可能性，即未来表现与假设的历史测试结果相似的可能性。询问真正的专家--简单就是最好！

适用于不同规模的账户： 针对不同账户规模推荐不同的投资组合，而不会明显改变按百分比计算的回报比例。小型、中型、大型和专业规模的账户均可使用同一系统进行交易。适合所有账户规模的交易者。

易于交易： 所有订单，包括入市和出市订单，均在次日开市时执行，无需在白天监控市场。与使用日内硬止损执行的订单相比，"开盘即市 "订单还能最大限度地减少市场滑点。

完全对称的交易逻辑： 不偏向多头或空头交易。

使用当日日线数据。可与几乎所有提供可靠日终柱状图数据的供应商的数据一起使用。

完全适用于多单位交易，可采用任何资金管理公式。请参阅下面的示例，其中应用了一个简单的固定分数资金管理公式。这将使您的账户实现指数增长而非线性增长。

《期货真相》（Futures Truth）是一家致力于测试和跟踪交易系统的独立第三方实体，对该系统进行了测试、验证和跟踪。

简介：
此系统依赖简单的数学公式，不带主观成分完全客观地进行交易，并可以在多个市场使用，是一个长线趋势交易系统。

    由Petros Development Corp在2001年开发，于2002年4月发布，且业绩在公开发布之后依然能保持稳定。平均每笔交易的持仓时间为60-65天，交易终止点根据持仓时间而定，而不是根据价格是该系统的一大特点。此系统采用同一套规则和参数面对不同的市场，属于非曲线匹配系统，在发布后将近十年的时间里，验证了样本内测试和样本外测试的结果一致。因为日线模型，所以不必天天盯市，均在下一日开盘执行所有的进场出场指令，大小不同的资金账户都可使用。

Mlticharts平台程式码：（仅供参考）

Inputs: Initial_Risk_Limit(4000);
Variables: TxtRef(0), TxtResult(0), Donchian_Entry(50), Upper_Band(0);
Variables: Lower_Band(0), SignalDate(""), TitleString(""), RiskString("");
Variables: Flag(0), FileStr(""), Value1(0), Value2(0), Value3(0);
Variables: Value4(0), Value5(0), Value6(0), Value7(0), Value8(0);
   Value1 = Average (CLOSE, 100) ;
   Value2 = Highest (CLOSE, Donchian_Entry)[1] ;
   Value3 = Lowest (CLOSE, Donchian_Entry)[1] ;
   Value4 = Average (CLOSE, 25) ;
   Value5 = Average (CLOSE, 50) ;
   Value6 = Average (CLOSE, 75) ;
   Value7 = (CLOSE-Value1)*BIGPOINTVALUE ;
   Value8 = (Value1-CLOSE)*BIGPOINTVALUE ;
   Upper_Band = Value1+StdDev (CLOSE, 100) ;
   Lower_Band = Value1-StdDev (CLOSE, 100) ;
   
   IF (MARKETPOSITION = 0) AND CLOSE > Value2 AND CLOSE > Upper_Band AND Value7 < Initial_Risk_Limit THEN BEGIN
      BUY next bar market ;
      Flag =+1;
   END ;
   
   IF (MARKETPOSITION = 0) AND CLOSE < Value3 AND CLOSE < Lower_Band AND Value8 < Initial_Risk_Limit THEN BEGIN
      SELLSHORT next bar MARKET ;
      Flag =-1;
   END ;
   
   IF (MARKETPOSITION =+1) AND ((CLOSE-ENTRYPRICE)*BIGPOINTVALUE) > 10000 THEN SELL next bar MARKET ;
   IF (MARKETPOSITION =+1) AND BARSSINCEENTRY (0) > 99 AND CLOSE < Value4 THEN SELL next bar MARKET ;
   IF (MARKETPOSITION =+1) AND BARSSINCEENTRY (0) > 74 AND CLOSE < Value5 THEN SELL next bar MARKET ;
   IF (MARKETPOSITION =+1) AND BARSSINCEENTRY (0) > 49 AND CLOSE < Value6 THEN SELL next bar MARKET ;
   IF (MARKETPOSITION =+1) AND CLOSE < Value1 THEN SELL next bar MARKET ;
   IF (MARKETPOSITION =-1) AND ((ENTRYPRICE-CLOSE)*BIGPOINTVALUE) > 10000 THEN BUYTOCOVER next bar MARKET ;
   IF (MARKETPOSITION =-1) AND BARSSINCEENTRY (0) > 99 AND CLOSE > Value4 THEN BUYTOCOVER next bar MARKET ;
   IF (MARKETPOSITION =-1) AND BARSSINCEENTRY (0) > 74 AND CLOSE > Value5 THEN BUYTOCOVER next bar MARKET ;
   IF (MARKETPOSITION =-1) AND BARSSINCEENTRY (0) > 49 AND CLOSE > Value6 THEN BUYTOCOVER next bar MARKET ;
   IF (MARKETPOSITION =-1) AND CLOSE > Value1 THEN BUYTOCOVER next bar MARKET ;
