https://mp.weixin.qq.com/s?__biz=MzIwMzEzMDY2OQ==&mid=2648422418&idx=1&sn=0049f0581e78ce7544a0bb622584f703&chksm=8f16f54d75c31271c8bccf343dd7a69aa8665d271b998cae2ead84a7148f15dfed53ae61e078&mpshare=1&scene=1&srcid=0612gLhNbVwgG2vqVt6Y6OiN&sharer_shareinfo=58d03c59444dbd8bd1d45516934ae47b&sharer_shareinfo_first=58d03c59444dbd8bd1d45516934ae47b&exportkey=n_ChQIAhIQ6hqQtXHmghR%2Bompu0At8sRL2AQIE97dBBAEAAAAAAKELOWILAl0AAAAOpnltbLcz9gKNyK89dVj0tPxrYeAaPG3KxhCBmOtmBGzbCDCT5js6qP1BIrY0tLTDwdnQci56ubWBf%2BIp6yhmscayg7LMIVavoY76y9PJjhowe1d4od117dNZw4uUiahvvaaj2bcAfye6OmsFVVhMZr2ONqnG0kovSOBLaOB34T27TAmgLFVvrdIPKQ%2BgN81gx23i%2F3nvkaxObqGUL4%2F0oUPooBPw2dLXEEgxAx8M9iWE1115aqa8GlDb3LtTjhwaMP2iLYBC9InB3Gy%2FVw8cTtDTip3V2%2BPShOx5JaXCDA%3D%3D&acctmode=0&pass_ticket=QuDtjJH0SwCPTcxHMErJ986Dk86fwyRERE5Hx5HpNZFQwsmUFjhttnG9rGponXoS&wx_header=0#rd

一,简介
R-Breaker 是一种经典的日内交易策略，结合了趋势跟踪与反转交易逻辑，主要应用于期货市场。其核心原理是通过前一日价格数据计算六个关键价位，指导当日的交易决策。此系统不持仓过夜，是日内交易策略，专门使用在股票指数上的交易系统。结合了趋势和反转两种交易方法是该系统的特点，止损或是收盘为出场指令，每天不超2笔交易。已经在市场上存活了14年之久的R-breaker，系统的交易法则自1993年公开发布以来没有改变过。该系统当指数的日内波动较小时没有交易机会，较大时收益颇丰。

二,交易系统的基本逻辑如下：
　1.根据前一个交易日的收盘价、最高价和最低价数据通过一定方式计算出六个价位，从大到小依次为：突破买入价、观察卖出价、反转卖出价、反转买入价、观察买入价、突破卖出价。
　　以此来形成当前交易日盘中交易的触发条件。这里，通过对计算方式的调整，可以调节六个价格间的距离，进一步改变触发条件。
　2. 追踪盘中价格走势，实时判断触发条件。具体条件如下：
    当日内最高价超过观察卖出价后，盘中价格出现回落，且进一步跌破反转卖出价构成的支撑线时，采取反转策略，即在该点位（反手、开仓）做空；
　  当日内最低价低于观察买入价后，盘中价格出现反弹，且进一步超过反转买入价构成的阻力线时，采取反转策略，即在该点位（反手、开仓）做多；
　　在空仓的情况下，如果盘中价格超过突破买入价，则采取趋势策略，即在该点位开仓做多；
　　在空仓的情况下，如果盘中价格跌破突破卖出价，则采取趋势策略，即在该点位开仓做空。
　　3. 设定止损条件。当亏损达到设定值后，平仓。
　　4. 设定过滤条件。当前一个交易日波幅过小，该交易日不进行交易。
　　5. 在每日收盘前，对所持合约进行平仓。
　　6. 可使用1分钟、5分钟或10分钟等高频数据进行判断。
三,核心原理
1‌.价位计算‌

根据前一交易日的最高价（H）、最低价（L）、收盘价（C），计算以下六个关键价位（从高到低排序）：

‌突破买入价（Bbreak）‌：触发趋势做多的价位。

‌观察卖出价（Ssetup）‌：判断反转信号的观察点。

‌反转卖出价（Senter）‌：触发反手做空的价位。

‌反转买入价（Benter）‌：触发反手做多的价位。

‌观察买入价（Bsetup）‌：判断反转信号的观察点。

‌突破卖出价（Sbreak）‌：触发趋势做空的价位。

（具体计算公式因版本不同存在差异，常见方法见下文详解）

2.交易逻辑‌
持多单时：若当日最高价 ‌> Ssetup‌ 后，价格回落 ‌< Senter‌，则反手做空；
持空单时：若当日最低价 ‌< Bsetup‌ 后，价格反弹 ‌> Benter‌，则反手做多
。
若盘中价格 ‌> Bbreak‌，开仓做多；
若盘中价格 ‌< Sbreak‌，开仓做空
。
‌趋势策略（空仓时适用）‌：
‌反转策略（持仓时适用）‌：
3.关键参数与公式
不同来源的计算公式略有调整，常见版本包括：

‌基础版公式‌：

中心价位（P）=（H + L + C）/ 3

示例：Bbreak = H + 2P – 2L，Ssetup = P + H – L。

‌参数优化版‌：

引入可调参数（如 a, b, c, d）动态优化价格间距，例如：

Ssetup = H + a ×（C - L）

Bbreak = Bsetup + d ×（Ssetup - Bsetup）。

4.公式总结（常见版本）

Image
四,策略源码(仅供参考)
{***********系统设置*******************

交易时间：9:00至14:55(或开盘时间至收盘时间减一个bar的时间用来平仓)

仅使用MMStop $1000

昨收盘前清仓

10分钟时间框架(推荐)

******************************************}

input:notbef(0900),notaft(1450);

var:f1(.35),f2(0.07),f3(.25),reverse(2.00),rangemin(1.15),xdiv(3);

var:ssetup(0),bsetup(0),senter(0),benter(0),bbreak(0),sbreak(0), ltoday(0),hitoday(9999),startnow(0),div(0), rfilter(false);

if currentbar=1 then startnow=0;

div=maxlist(xdiv,1);

if Date>Date[1] then begin

  startnow=startnow+1;
  ssetup=hitoday[1]+f1*(Close[1]-ltoday[1]); 
  senter=((1+f2)/2)*(hitoday[1]+Close[1])-(f2)*ltoday[1];
  benter=((1+f2)/2)*(ltoday[1]+Close[1])-(f2)*hitoday[1];
  bsetup=ltoday[1]-f1*(hitoday[1]-Close[1]);
  bbreak=ssetup+f3*(ssetup-bsetup);
  sbreak=bsetup-f3*(ssetup-bsetup);
  hitoday=high;
  ltoday=low;
  rfilter=hitoday[1]-ltoday[1]>=rangemin;
end;

if h>hitoday then hitoday=h;
if l<ltoday then ltoday=l;

if t>=notbef and t<notaft and startnow>=2 and rfilter and date>entrydate(1) then begin
  if hitoday>=ssetup and marketposition>-1 then SELL("Rlev SE")next bar at senter+(hitoday-ssetup)/div stop;
  if ltoday<=bsetup and marketposition<1 then BUY("Rlev LE")next bar at benter-(bsetup-ltoday)/div stop;

  if marketposition=-1 then BUY("RbUP LE")next bar at entryprice+reverse stop;
  if marketposition=1 then sellshort("RbDN SE")next bar at entryprice-reverse stop;

  if marketposition=0 then  BUY("Break LE")next bar at bbreak stop;
  if marketposition=0 then sellshort("Break SE")next bar at sbreak stop;
end;

if t>=notaft and t<>sess1endtime then begin
  if marketposition=-1 then buytocover("RbUP SX")next bar at entryprice+reverse stop;
  if marketposition=1 then sell("RbDN LX")next bar at entryprice-reverse stop;
  buytocover("Late SX")next bar at high+.05 stop;
  sell("Late LX")next bar at low -.05 stop;
END;

IF T=SESS1FIRSTBARTIME OR T[1]=SESS1FIRSTBARTIME THEN
IF (INTPORTION(CURRENTBAR/2))*2=CURRENTBAR THEN buytocover("EXPIRED")this bar at Close ELSE SELL("EXPIRED ")this bar at Close;
五,绩效回测(仅供参考)