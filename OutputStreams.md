# Builtin OutputStreams
Escpos-coffee have some builtin OutputStreams to send data to the printer:

## PrinterOutputStream 
Problably it is the most common used outputstream on escpos-coffee, its because its simplicity of usage and
it uses  standard java resources. 
Supply outputStream to any installed printer.

| Platform | Compatibility |
| --- | --- |
| Linux | yes |
| Windows | yes |
| Mac | yes |
| Android | no |

### Listing all installed printers
```java
String[] printServicesNames = PrinterOutputStream.getListPrintServicesNames();
for (String printServiceName : printServicesNames) {
    System.out.println(printServiceName);
}
```

### Using the PrinterOutputStream
```java
escpos = new EscPos(new PrinterOutputStream("your printer name obtained above"));
escpos.writeLF("Hello PrinterOutputStream");;
// do not forget to close...
escpos.close();
```
[get source-code like this](https://github.com/anastaciocintra/escpos-coffee-samples/blob/master/usual/getstart/src/main/java/GetstartSample.java)

## TcpIpOutputStream 
If you have one Ethernet printer, you can use TcpIpOutputStream

| Platform | Compatibility |
| --- | --- |
| Linux | yes |
| Windows | yes |
| Mac | yes |
| Android | yes |


### Using the TcpIpOutputStream
```java
TcpIpOutputStream outputStream = new TcpIpOutputStream(host,port)
EscPos escpos = new EscPos(outputStream);
escpos.writeLF("Hello TcpIpOutputStream");
escpos.close();
```
[get source-code like this](https://github.com/anastaciocintra/escpos-coffee-samples/blob/master/usual/tcpip-stream/src/main/java/TcpIpSample.java)

# Other OutputStreams found on samples
For now can be used, but are still considered beta version:

## UsbStream
Offers usb OutputStream. 

| Platform | Compatibility |
| --- | --- |
| Linux | yes |
| Windows | yes |
| Mac | unknown |
| Android | no |

[complete project here](https://github.com/anastaciocintra/escpos-coffee-samples/tree/master/miscellaneous/Usb4JavaStream)


## SerialStream
Offers usb Serial port OutputStream. 

| Platform | Compatibility |
| --- | --- |
| Linux | yes |
| Windows | yes |
| Mac | unknown |
| Android | no |

[complete project here](https://github.com/anastaciocintra/escpos-coffee-samples/tree/master/miscellaneous/SerialStream)
