# This is an open source project, you have the right to use it for any reason

# The library supports connecting to online payment gateways
### in case of PROD please update from
`AllPayment paymentHelper = new AllPayment(config, true);`
to
`AllPayment paymentHelper = new AllPayment(config, false);`
## **1. Alepay** 
Url: https://alepay.vn/index#/alepay
Sandbox register: https://alepay-v3-dev.nganluong.vn/merchant/vi/dashboard/register
Get payment config url: https://alepay-v3-dev.nganluong.vn/merchant/vi/merchant/create

Get the checkout Url, redirect the client to the payment gateway (ATM, IB, QRCODE, VIETQR, BANK_TRANSFER_ONLINE)
Test function example
<pre>
  PaymentConfig config = new PaymentConfig{
     PaymentCode= PaymentCode.Alepay,
     Token= "nScDKVsTlaf8q2M7WkzS8c2CwqxE7q",
     ChecksumKey = "mGzAYcOtYlXJ7bcbmAkMgRZ5CsJvSN",
     MerchantPassword= "MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCFkLliQPNHekG8T7PEI1l8P5kALF4pQUaLDWoclybS4WD2htd0ieN1covXlf"
 };    

    OrderModel order = new OrderModel
    {
        tokenKey = config.Token,
        allowDomestic = true,
        amount = 10000000,
        buyerAddress = "Hoan Kiem",
        buyerCity = "Ha Noi",
        buyerCountry = "Viet Nam",
        buyerEmail = "thangtd.hn@gmail.com",
        customMerchantId = "OD01",
        orderCode = "OD01",
        orderDescription = "some text",
        returnUrl = "https://yourpage.com/paymentcallback",
        checkoutType = 3,
        cancelUrl = @"https://yourpage.com/paymentCancel",
        currency = "vnd",
        buyerName = "Trần Duy Thắng",
        buyerPhone = "0906006580",
        totalItem = 1
    };
    IAllPayment paymentHelper = new AllPayment(config, true);
    var postData = paymentHelper.GetRedirectUrl(order);
     postData.checkoutUrl
}
</pre>

## Test card information
 Loạithẻ /Sốthẻ /Ngàyhếthạn(mm/yy) /CVV(3digits)

 Visa 4456530000001005 12/25 123

 Visa 4456530000001096 12/25 123

 MasterCard 5200000000001005 12/25 123

JCB 3566111111111113 12/25 12

OPT : 1234

**After successful payment, Alepay portal will call the specified url with param "_transactionCode_"**

They use this transactionCode to call Alepay again to check. Then you can update the order or do whatever you want
Please replace the token variable with the **transactionCode **param passed from returnUrl = "https://yourpage.com/paymentcallback/?transactionCode=ALE00T7T4&errorCode=000&cancel=false",

You can customize this url at the checkout Url step
<pre>
  [TestMethod]
  public void TestAlepayCallback()
  {
      string token = string.Empty;
      PaymentConfig config = new PaymentConfig
      {
          PaymentCode = PaymentCode.Alepay,
          Token = "nScDKVsTlaf8q2M7WkzS8c2CwqxE7q",
          ChecksumKey = "mGzAYcOtYlXJ7bcbmAkMgRZ5CsJvSN",
          MerchantPassword = "MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCFkLliQPNHekG8T7PEI1l8P5kALF4pQUaLDWoclybS4WD2htd0ieN1covXlf"
      };        
      IAllPayment paymentHelper = new AllPayment(config, true);
      var postData = paymentHelper.ProcessCallBackData(token);
      Assert.IsTrue(!string.IsNullOrEmpty(postData.code) && Convert.ToInt32(postData.code) == 0);
  }
</pre>