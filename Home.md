The library supports connecting to online payment gateways

**1. Alepay** 
Url: https://alepay.vn/index#/alepay

Get the redirect URl, redirect the client to the payment gateway including Alepay


` 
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
         returnUrl = "https://anpero.com/paymentcallback",
         checkoutType = 3,
         cancelUrl = @"https://anpero.com/paymentCancel",
         currency="vnd",
         buyerName ="Trần Duy Thắng",
         buyerPhone="0906006580",
         totalItem=1
     };
     IAllPayment paymentHelper = new AllPayment(config,true);
     var postData = paymentHelper.GetRedirectUrl(order);
     Assert.IsTrue(!string.IsNullOrEmpty(postData.code) && Convert.ToInt32(postData.code) == 0);
  `