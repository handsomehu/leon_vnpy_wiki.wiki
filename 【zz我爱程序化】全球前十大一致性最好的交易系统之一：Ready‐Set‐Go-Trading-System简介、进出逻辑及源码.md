https://mp.weixin.qq.com/s?__biz=MzIwMzEzMDY2OQ==&mid=2648422403&idx=1&sn=f1cb7b25ff1ea628e0188894386c9806&chksm=8fb964f09e5eb76e14e980ad822e1bd1bba43d3daef9dc1a59439de7f573ddf834c1b21ee625&mpshare=1&scene=1&srcid=0612ocbygJ7VV8bb84X7Prjz&sharer_shareinfo=df1e33bb9ed9ee8542d23a9cb33a5a00&sharer_shareinfo_first=df1e33bb9ed9ee8542d23a9cb33a5a00&exportkey=n_ChQIAhIQQ%2BfLHlLZ0Y2kQVvFbQyXnhL2AQIE97dBBAEAAAAAAEDJKKqHwDwAAAAOpnltbLcz9gKNyK89dVj0qvJM9J%2BCrJdZfDVvBHFsSBj2Y0cLUfvX%2BsuZZ%2FR9%2Bq439QsWBOmYz%2FKLqBAoXfZgKVPiQ9bxW1RacGwlA2oiCkENKNrGYje8krH1zOVok5hS%2Bozd7XklfksgPS8IxL7VW%2Bh1TQsOifmf46CFCacKVZQ98mG1Zyvq7hoxDsDp3MzWAzQdJgqPVVP9RYDWzNXd2RvDgJ53jEg7wCZKbztd261jEgYmbUD%2FG%2FCBVSXX9cyMqIit8YLLNK3uq7T1%2BCaE8mWSeB%2BYKMdpJIj%2BpRRZfw%3D%3D&acctmode=0&pass_ticket=Sn46fJBX%2B3WPQuAQTtnscD3SWLSo7xZ7%2Fzeg5gvfZsYqwArIIrdMsaV%2Bhn7NlI6A&wx_header=0#rd

1. 概述

Ready-Set-Go 系统之所以得名，是因为它需要市场出现非常特定的 3 个阶段的动作才能入场（1-准备，2-设定，3-行动）。Ready-Set-Go 是一个长期突破系统，通过识别并利用显著的失败摆动枢轴点作为入场信号进行交易。该系统采用基于波动率过滤通道的跟踪止损，以及资金管理止损。入场点的显著枢轴点、通道大小和波动率过滤器均具有适应性，会根据底层趋势的强度进行调整。

Ready-Set-Go的持仓时间从快速止损的1-2周，到个别案例中的6个月甚至1年不等。该交易系统同时进行多空交易，但极少出现从多头转为空头或反之的情况。一旦建仓，资金管理止损立即生效。该止损将被跟踪止损取代，当跟踪止损高于（多头）或低于（空头）资金管理止损时触发。若任一止损被触发，头寸将被平仓，交易者等待新信号以在同一方向或相反方向重新入场。Ready-Set-Go系统在其最简形式下可视为一个自适应枢轴点突破系统，搭配自适应通道基准止损及波动性过滤器。

2.进出逻辑

尽管Ready-Set-Go系统涉及的交易概念非常简单明了，但在对大型多元化商品组合应用该系统时，会涉及大量常规计算。手动进行这些计算容易出错，并必然会给您的交易引入错误。这些计算最好交给计算机处理，为此，我们为每位客户提供Ready-Set-Go程序在TradeStation Easy Language中的副本。以下步骤旨在帮助您全面理解该系统，从而更有可能具备成功交易该系统的信心。

步骤

1 - 计算13周期ADX值

2 - 根据当前K线的ADX值计算Ready-Set-Go入场枢轴点

3 - 计算资金管理止损位

4 - 无论做多还是做空，根据当前K线的ADX值计算Ready-Set-Go平仓点

5 - 根据当前K线的ADX值计算波动性平仓过滤器的值

6 - 计算买入止损或卖出止损平仓点

7 - 跟随交易

3.程式码:(做多进场)

INPUT: 
Length1(13) {Bars in ADX,DMI Calculation},
Length2(13) {ADX Lowest Action Level},
Length3(8) {Incremental ADX Action Level Increase},
Length4(5) {Most Bars for SwingBars},
Length5(3) {2nd Most Bars for SwingBars},
Length6(2) {3rd Most Bars for SwingBars},
Length7(1) {Fewest Bars for SwingBars};


VAR:  
HighPrice(-999999), 
LowPrice(999999), 
SwingHigh(0), 
SwingLow(0), 
Counter(0),
PrevSwingHighBar(0), 
SwingBarCount(0), 
LowestSwingLow(0), 
LowestSwingLowBar(0), 
SwingLowFound(False), 
LowtoHighBars(0), 
LongPrice(0), 
LongBar(0), 
LongSetUp(False), 
PrevSwingLowBar(0), 
HighestSwingHigh(0), 
HighestSwingHighBar(0),
SwingHighFound(False),
LastLongBar(0),
LastLongPrice(999999), 
SwingBars(13);


ARRAY: 
SwingHighBar[1500](0), 
SwingHighPrice[1500](0), 
SwingLowBar[1500](0), 
SwingLowPrice[1500](0);

{ ADX Filter }
If ADX(Length1) < (Length2+Length3) Then SwingBars=Length4;
If ADX(Length1) >= (Length2 +Length3) and ADX(Length1)<(Length2 + 2* Length3) Then  SwingBars=Length5;
If ADX(Length1) >=(Length2 + 2* Length3) and ADX(Length1)<(Length2 + 3* Length3) Then  SwingBars=Length6;
If ADX(Length1) >=(Length2 + 3* Length3) Then  SwingBars=Length7;


{ Long Trade Setup}
SwingLowFound = False;  SwingHighFound = False;
IF High > HighPrice Then HighPrice = High Else HighPrice = HighPrice[1];
IF Low < LowPrice Then LowPrice = Low Else LowPrice = LowPrice[1];

IF High < High[1] And High[1] > High[2] Then Begin
SwingHigh = SwingHigh + 1;  
SwingHighBar[SwingHigh] = CurrentBar - 1; 
SwingHighPrice[SwingHigh] = High[1];   
End;

IF Low > Low[1] And Low[1] < Low[2] Then  Begin
SwingLow = SwingLow + 1;                   { Pivot Low Counter }
SwingLowBar[SwingLow] = CurrentBar - 1;    { Most Recent Pivot Low Bar }
SwingLowPrice[SwingLow] = Low[1];          { Most Recent Pivot Low Price  }
End;

IF SwingHighBar[SwingHigh] = CurrentBar - 1 And SwingHighPrice[SwingHigh] < HighPrice And  SwingHigh > 1 And SwingLow > 1 Then  Begin
SwingBarCount = 0;
For Counter = SwingHigh - 1 DownTo 1 Begin
IF SwingHighPrice[SwingHigh] < SwingHighPrice[Counter] Then Begin
PrevSwingHighBar = SwingHighBar[Counter]; 
SwingBarCount = SwingHighBar[SwingHigh] - PrevSwingHighBar; 
Counter = 1; End;
End;

IF SwingBarCount >= SwingBars Then  Begin
LowestSwingLow = SwingLowPrice[SwingLow];    
LowestSwingLowBar = SwingLowBar[SwingLow];  
IF LowestSwingLowBar >= PrevSwingHighBar Then SwingLowFound = True;
For Counter = SwingLow - 1 DownTo 1 Begin
IF SwingLowBar[Counter] > PrevSwingHighBar Then Begin
IF LowestSwingLow > SwingLowPrice[Counter] Then Begin
LowestSwingLow = SwingLowPrice[Counter];  
LowestSwingLowBar = SwingLowBar[Counter]; 
SwingLowFound = True;  
End;
End Else
Counter = 1;  
End;
End; 

IF SwingLowFound Then Begin
LowtoHighBars = SwingHighBar[SwingHigh] - LowestSwingLowBar; 
IF LowtoHighBars >= SwingBars And SwingHighBar[SwingHigh] > LongBar Then  Begin         
LongPrice = SwingHighPrice[SwingHigh] + 1 * MinMove Point;
LongBar = SwingHighBar[SwingHigh];  
LongSetUp = True;  End;
End; End; 


{  Long Trade Entry   }         
IF High >= LongPrice And LongBar > LastLongBar  Then Begin
LongSetUp = False; 
LastLongPrice = LongPrice;  
LongPrice = 999999;  
LastLongBar = LongBar;
End;

IF LongSetUp Then Buy("RSG Buy") next bar at LongPrice Stop; 
4.回测(仅供参考)