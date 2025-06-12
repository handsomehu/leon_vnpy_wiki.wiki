一,简介
Golden SX 系统发布于1995 年，到目前16 年的时间里，仅2005 年一年不盈利。它可以同时交易在 13  个不同的品种上，并且采用相同的交易法则。Golden SX 采用一个十分有效的指标GSX Indicator，在开始交易前会先等市场有小幅回调再介入，以此来改进交易的成功率。系统有两种止损方法，一个是资金保护止损点，另一个是持有头寸后基于盈利的 止损，这样可以保护资金的同时保证盈利。新的改进版本Golden  SX Electronic 于2009 年发布。可以对其中2个参数做一定优化，也可以不优化。1983 年-2010 年的测试显示，该系统有60%的时间持有头寸，多个市场的平均胜率在56%左右。

二,源码[适用于multicharts平台](仅供参考)

Vars:V1(Range),MinProfit(1500),StopValue(1),Limits(30),Pct(0.25),ExitDays(30),ChanDays(70),LongEntry(0),LongExit(0),ShortEntry(0),ShortExit(0),AvgR(0),Multiplier(1);

If (CurrentBar=1) then begin
   MinProfit    = 1500; 
   StopValue    = (1500/BigPointValue); 
   Pct          = 0.25;
   Limits       = 35;
   ExitDays     = 30;
   Multiplier   =0.4;
   end;

V1 = Pct * Average(TrueRange,10);
AvgR = Average(TrueRange,5)[1];

{***CALCULATE ORDERS***}
LongEntry = 99999.0;
ShortEntry = 0.0;

If TrueRange > Multiplier*AvgR then begin
LongEntry = Highest(TrueHigh,70) + V1;
ShortEntry = Lowest(TrueLow,70) - V1;
LongEntry = MinList(Close+V1,LongEntry);  
ShortEntry = MaxList(Close-V1,ShortEntry);
end;

LongExit = EntryPrice - StopValue;
ShortExit = EntryPrice + StopValue;

If MaxPositionProfit > MinProfit then begin
	LongExit = MaxList(Lowest(TrueLow,ExitDays),LongExit);
	ShortExit = MinList(Highest(TrueHigh,ExitDays),ShortExit);
end;

	{ BUY ORDERS}
If	MarketPosition =-1 and ShortExit < LongEntry then BuytoCover("Short Exit") next bar at ShortExit Stop; {SHORT EXIT}
If 	LongEntry <> 99999.0 and (MarketPosition=-1 and LongEntry  <= ShortExit) or (MarketPosition=0)then Buy("Long Entry") next bar at LongEntry Stop; {LONG ENTRY}

	{ SELL ORDERS}
If	MarketPosition=1 and LongExit > ShortEntry then Sell("Long Exit") next bar at LongExit Stop; {LONG EXIT}
If 	ShortEntry <> 0.0 and (MarketPosition=1 and ShortEntry >= LongExit) or (MarketPosition=0) then Sell Short("Short Entry") next bar at ShortEntry Stop; {SHORT ENTRY} 

