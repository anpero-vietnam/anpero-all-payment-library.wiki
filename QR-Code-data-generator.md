This function only creates text with EMV standard, you can process and create QR code from the server or js later
# How to use QR Code data generator

## 1. Install Package
Using nuget: [https://www.nuget.org/packages/Anpero.PaymentHelper](https://www.nuget.org/packages/Anpero.PaymentHelper)

`using Anpero.PaymentHelper.Model;`
<pre>
string bankAccount = "005704060117832";
string bankId = "970441";
string message = "oD 12134";
string amount = "1000000";          
IAllPayment payment = new AllPayment(new PaymentConfig(),false);   
var qrCode = QRCodeGenerator.CreateQRCode(bankAccount, bankId, message, amount);    
</pre>