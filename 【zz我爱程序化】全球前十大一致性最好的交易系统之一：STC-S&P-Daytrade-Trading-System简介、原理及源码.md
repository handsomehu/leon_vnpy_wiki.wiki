一,简介
在我所知的所有市场中，没有哪个市场能像股票指数市场一样为您的投资带来如此高的回报。但您需要一个正确的交易系统。

我们的“STC波动率基准标普日间交易”程序是全国顶尖的交易系统之一。它被评为有史以来十大最佳交易系统之一。在发布后的交易中，该系统平均每月盈利超过$2,400。每次信号仅交易一份标普500期货合约。

当前股票和股票指数正处于波动期。我们的系统表现优异。它设计用于捕捉盘中涨跌波动。如果你使用这个系统交易，你无需关心市场走势。因为我们的系统能在牛市和熊市中均能获利。  

二,原理说明

基于波动率的日交易系统 - “交易是概率”

在日交易中获利的方法是首先识别高概率、大幅波动，然后充分利用这一波动。亏损（甚至失去理智）的方式是试图在一天内多次进出一个大行情。这是过度交易。我们的日交易系统旨在通过每天最多2笔交易捕捉当日主要行情。该系统平均每月进行10笔交易，即大约每隔一天进行一次交易。

我们的“V型”系统利用当前市场条件从高概率交易中获利。入场点和止损位是动态的，会随着波动性变化而每天调整。这在当前波动性加剧的时期尤为有用。首先，我们使用“HPT”指标来告诉我们何时不应交易。成功的交易有时需要保持观望。我们的研究已识别出最容易发生亏损的日子，系统会在这些日子禁止交易。

价格趋势指标

其次，市场以3至5天的波浪形式波动，而非直线运动。我们的“价格趋势指标”可识别超买和超卖状态。超买市场是做空的候选对象，超卖市场则是做多的候选对象。我们的首个交易入场方法是“开盘区间突破”。这被称为我们的“类型1”入场。

我们将以开盘价一定距离上方买入，以开盘价一定距离下方做空。在“PTI”识别出的超买条件下，我们缩短做空入场点，延长买入入场点，从而更容易做空超买市场。超卖市场则相反。请参见右侧图1中的“类型1突破”信号示例。

第三，当日的主要趋势有时会改变方向。这种情况最有可能发生在过去三到四天的最高点或最低点，或在跳空开盘后。这些日子有时被标记为“关键反转日”。

高级清仓反转增强

随着市场波动性增加，关键反转日近年来愈发频繁。我们的“高级清仓反转增强”入场策略旨在识别这些反转并于新趋势启动时入场。

动态风险暴露止损

最后，交易风险每天都在变化，因此止损也应随之调整。我们的系统采用“动态风险暴露止损”。这些止损会随着交易风险的变化而每天调整。

我们的V型日交易系统是一个盈利且经过验证的系统。它显示了连续七年的盈利记录。

自发布以来，该系统每年均实现盈利。盈利与回撤比率超过7:1。回撤水平较低。采用简单、逻辑清晰的交易设计。被《期货》杂志评为“有史以来十大交易系统”之一。发布后平均每月盈利$2,288。

三,适用于multicharts平台的程式源码[完整源码]

inputs: atrLen(10),stopAmtPoints(10.00),offSetAmt(.2),profitObj1(5),endTradeTime(1530);
vars: atrAmt(0),smallRange(false),canBuy(true),canSell(true),stb(0),sts(0),tkpS(0),tkpL(0),yesTrueRange(0);
vars: buysToday(0),sellsToday(0),j(0),longLossPt(0),shortLossPt(0);
value1 = 0;
for j = 1 to atrLen
begin
value1 = value1 + maxList(closeD(j+1),highD(j)) - minList(closeD(j+1),lowD(j));
end;
atrAmt = value1/atrLen;
yesTrueRange = maxList(closeD(2),highD(1)) - minList(closeD(2),lowD(1));
smallRange = yesTrueRange < atrAmt;
if(date<>date[1]) then begin
canBuy = false;
canSell = false;
buysToday = 0;
sellsToday = 0;
end;
if marketPosition = 1 then buysToday = 1; 
if marketPosition =-1 then sellsToday = 1;

stb = openD(0) + offSetAmt * atrAmt;
sts = openD(0) - offSetAmt * atrAmt;
if(closeD(1)>=closeD(2) and smallRange) then canBuy = true;
if(closeD(1)<closeD(2) and smallRange) then canSell = true;
if(canBuy and buysToday = 0 and time < endTradeTime) then buy("SFOBuy") 2 contracts next bar stb stop;
if(canSell and sellsToday = 0 and time < endTradeTime ) then sellShort("SFOSell") 2 contracts next bar sts
stop;
if currentContracts = 2 and marketPosition = 1 and highD(0) > entryPrice + profitObj1 then sell("LongProf1")1 contract next bar at highD(0) - 5 stop;
if currentContracts = 2 and marketPosition =-1 and lowD(0) < entryPrice - profitObj1 then buyToCover("ShrtProf1") 1 contract next bar at lowD(0) + 5 stop;
if currentContracts = 1 then sell("L-BreakEven") next bar at entryPrice stop;
if currentContracts = 1 then buyToCover ("S-BreakEven") next bar at entryPrice stop;
if marketPosition = 1 then sell("MM-L-Out") next bar at entryPrice - stopAmtPoints stop;
if marketPosition =-1 then buyToCover("MM-S-Out") next bar at entryPrice + stopAmtPoints stop; 
setExitOnClose;

四,回测及绩效(仅供参考)