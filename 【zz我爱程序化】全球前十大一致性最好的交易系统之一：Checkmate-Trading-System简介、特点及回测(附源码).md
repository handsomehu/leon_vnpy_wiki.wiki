https://mp.weixin.qq.com/s?__biz=MzIwMzEzMDY2OQ==&mid=2648422386&idx=1&sn=d9017d86d675106c7ffb62d8a35b4bda&chksm=8f9dcd1e14bc2930755d20e3e49099686ee86dad0c1e1d4fd6021494744fcf9206bad8cd2a20&mpshare=1&scene=1&srcid=06126FIz3mJ3LHakIGd0J5a0&sharer_shareinfo=7900cc99391d05a33408261610c96c6d&sharer_shareinfo_first=7900cc99391d05a33408261610c96c6d&exportkey=n_ChQIAhIQVwtQ5ap06sYx4sKqy3kcYxL2AQIE97dBBAEAAAAAAMdbEHSVQ4gAAAAOpnltbLcz9gKNyK89dVj065VJVYmtTfLd3JjdEv4U94y9x%2BYjZLFzhU7vvs0BF7z4kGFLtJ5UiJ6AspztN1VrWbgybBa2kpnO0F6bbK7GcYe2dfrK2ZJwmrl%2FRREULdjMQhLu1A5sNR2gYL54QWUwvvG3nvKUq7tbuw1SH4mm7juVkPYhkvp8x2Kxk72nmaC7Ux9DJlWibsJ2Dp%2BVd5y5K%2BkW5%2F9hc3ZTm3Ri1r7EOEWUdZ1zyyVVYr%2BSFIqFotn%2FWZOuZ5fysFkT4U06nfexDXOXg7nDD104HjBBOV59hw%3D%3D&acctmode=0&pass_ticket=iMVMawF6rW0fpzaHC8jULhM3HGGQU4Z9NxURGpZdwF%2F%2FsLKw7GaLClYoiMrWr7ZQ&wx_header=0#rd



Checkmate Trading System（将军交易系统）是一款在量化交易领域具有较高声誉的经典策略模型，其核心特点在于追求收益的一致性和风险控制。其主要特性可归纳如下：

一、核心特点

‌收益稳定性‌

系统设计重点强调收益率的一致性，避免业绩大幅波动，通过严谨的策略逻辑确保长期稳定盈利2。

‌低回撤控制‌

以最小化回撤为目标，通过严格的止损机制和仓位管理降低极端市场风险。

‌多市场适用性‌

系统支持在多个相关性较低的市场（如商品、外汇、股指等）运行，分散单一市场风险。

二、策略定位与比较

‌策略类型‌：属于中长线趋势追踪策略，与Aberration等系统类似，但更侧重风险控制而非高收益弹性。

‌业绩表现‌：在权威评选中因稳定性被重点关注，但其短期收益率未进入历史前十榜单（如2011年FT杂志排名）。

三、应用场景

适用于对资金安全要求较高、追求稳健复利的机构投资者或保守型交易者。

四、Checkmate Trading System 与 Aberration 交易系统对比

1、策略目标对比

Image
‌2. 核心机制差异‌

‌进场逻辑‌

‌Checkmate‌：严格筛选进场点，同时监控多品种但实际交易频率低，保证金占用少。

‌Aberration‌：基于价格通道突破进场，在波动率扩大时触发交易。

‌离场机制‌

‌Checkmate‌：采用改进趋势过滤，常在行情拐点（近期高点/低点）主动止盈，减少回撤。

‌Aberration‌：趋势跟随策略，持仓周期长，盈利回撤幅度通常较大。

‌3. 市场适应性与表现

Image
4. 用户适应性‌

‌Checkmate‌：适合小资金账户及风险厌恶型交易者，低保证金需求与心理舒适度是核心优势。

‌Aberration‌：适合能承受较大回撤、追求高收益弹性的资金，需多市场分散风险。

‌5、关键差异总结‌：

① ‌目标差异‌：Checkmate以稳定性为核心，Aberration以趋势盈利为核心；

② ‌参数哲学‌：Checkmate拒绝参数优化，Aberration接受品种差异化调整；

③ ‌离场智慧‌：Checkmate主动捕捉拐点止盈，Aberration坚守趋势直至反转。

五、附源码适用于multicharts平台：

Inputs: x(barssinceentry), y(24), VFILTER(true);

If ADX(18)2 BAR AGO < 20 and ADX(18)1 BAR AGO > 20 then condition5 = TRUE;
If condition5 = TRUE and ADX(18) > ADX(18)1 BAR AGO + 1 and ADX(18)3 BAR AGO< 20 and DMIPLUS(18) > DMIMINUS(18) then Buy Next Bar at OPEN ;
If condition5 = TRUE and ADX(18) > ADX(18)1 BAR AGO + 1 and ADX(18)3 BAR AGO< 20 and DMIPLUS(18) < DMIMINUS(18) then SellShort Next Bar at OPEN ;

If BARSSINCEENTRY > 1 and HIGH >= (( CLOSE x BAR AGO ) + (AVGTRUERANGE(3) *(y / 4))) then condition1 = TRUE;
If condition1 = TRUE then Sell Next Bar at LOWEST( LOW , 2) STOP ;
If condition1 = TRUE and LOW <= LOWEST( LOW , 2) then condition1 = FALSE;

六、回测（螺纹指数5分钟，仅供参考！）