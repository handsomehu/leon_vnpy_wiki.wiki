# Risk 1 
## 从origin merge部分代码，其中将持仓量转为整数的部分取消，恢复为旧的版本， 我记得之前这样在报单是偶尔会报数据类型不匹配的错误。
现在觉得merge,观察一段时间，如果还出现错误就改回来。
###  2  vnpy/trader/gateway/ctpGateway/ctpGateway.py 
@@ -1485,7 +1485,7 @@ def sendOrder(self, orderReq):
        if orderReq.priceType == PRICETYPE_FOK:
            req['OrderPriceType'] = defineDict["THOST_FTDC_OPT_LimitPrice"]
            req['TimeCondition'] = defineDict['THOST_FTDC_TC_IOC']
**            req['VolumeCondition'] = int(defineDict['THOST_FTDC_VC_CV'])**
            **req['VolumeCondition'] = defineDict['THOST_FTDC_VC_CV']**

        self.reqOrderInsert(req, self.reqID)
