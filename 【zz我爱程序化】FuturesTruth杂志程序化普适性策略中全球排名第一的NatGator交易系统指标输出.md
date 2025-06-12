https://mp.weixin.qq.com/s?__biz=MzIwMzEzMDY2OQ==&mid=2648422357&idx=1&sn=b762e09f6c1058474096d93aa7ecb95e&chksm=8fa72faef39531f452dfb6bd26c87f6beb372e1693c33368fd03fff43e1607567f3cccc40cea&mpshare=1&scene=1&srcid=0612y5dg77Ri1pTakaZwrBXr&sharer_shareinfo=55a51b402ac6ae8091cde05573ac7df6&sharer_shareinfo_first=55a51b402ac6ae8091cde05573ac7df6&exportkey=n_ChQIAhIQoM8uyt56rYb1mmqh7pAI2xL2AQIE97dBBAEAAAAAAP6iLQw%2Bs1cAAAAOpnltbLcz9gKNyK89dVj0o9b8FtyDjkP2otTaPdPDYbKeuTmrQAfpqrLQCQjkJd9%2B83zjlDhmIhomCxrgvW6H45akj1D%2FHGDE50Kgwmwl7PF2cr4tLx3p673q9VBpFDW%2BfEJg8npgsaG3ymxAgJd0Ml9ZWpZxBlvFd74RKMjgabJ41crwKMMgNABU6OC9w5EN04KK%2BIZDzWYemfAeIDYSMQEW8i4HWjfacyHxfeHJ1WYNUJKJkF3drR%2FnwlOeIr3BBigMfxkX1debQGAbI4mHhVe4TXiWLyVk2HhgWwKtvQ%3D%3D&acctmode=0&pass_ticket=i9%2FC8%2Fh%2FOeP8qhHQ8PSRv3r7pV0jcj9kkBO7%2B2fcd5gid9gxIybcw9ffkoPgTRZS&wx_header=0#rd


NatGator是美国权威杂志《Futures Truth Magazine》2011年评选的全球十大程序化交易系统之一，年收益率达237.8%，位列榜首。
思路：
1、本策略主要调用收盘价和开盘价。
2、用收盘价减开盘价做diff价差。
3、用前一根bar的收盘价减当根bar的开盘价做价差diff2.
4、做diff的lenb简单平均。
5、做diff2的lens简单平均。
6、做diff减diff2的价差。
7、全部输出4，5，6三个变量。
源码：
// FuturesTruth杂志程序化普适性策略中全球排名第一的NatGator交易系统指标输出///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
	//两个参数
	int  LenB = 3;//买入参数
	int	 LenS = 3;//卖出参数

	//声明变量
	vector<double> closeprice,openprice;//一个收盘价数组变量，一个开盘价数组变量
	closeprice.clear();
	openprice.clear();
	closeprice = SeriesClose();//将收盘价序列存入收盘价数组变量,正序数组
	openprice = SeriesOpen();//将开盘价序列存入开盘价数组变量，正序数组

	//做收盘价与开盘价的价差close-open
	vector<double>diff;
	diff.clear();
	diff = SeriesMinus(closeprice, openprice);

	//做close-open的LenB周期简单平均
	vector<double>avgB;
	avgB.clear();
	avgB = SeriesAverage(diff, LenB);//做diff的LenB周期平均

	//做close[1]数组
	vector<double>closeref1;
	closeref1.clear();
	closeref1 = SeriesForwardref(closeprice, 1);

	//做close[1] - open数组
	vector<double>diff2;
	diff2.clear();
	diff2 = SeriesMinus(closeref1, openprice);

	vector<double>avgS;
	avgS.clear();
	avgS = SeriesAverage(diff2, LenS);//做diff2的LenS周期平均

	//做diff-diff2的离差
	vector<double>avgdiff;
	avgdiff.clear();
	avgdiff = SeriesMinus(avgB, avgS);//做diff - diff2价差

	//输出三个值至面板
	int idx = avgB.size() - 1;
	int idx2 = avgS.size() - 1;
	int idx3 = avgdiff.size() - 1;

	string print = "  NatGator输出值最新Pbuy值为：" + to_string(avgB[idx]) + "  最新Psell值为：" + to_string(avgS[idx2]) + " 最新Pdif值为：" + to_string(avgdiff[idx3]);
	InsertLog(print);
	// FuturesTruth杂志程序化普适性策略中全球排名第一的NatGator交易系统指标输出///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
