### Start | All Programs | Microsoft Visual Studio 2012 | Visual Studio Tools | Developer Command Prompt for VS2012 | right click and "Run as administrator" 

<div style='float: center'>
  <img style='width: 600px' src="https://github.com/aduguid/ScriptHelp/blob/master/Images/Wiki/DeveloperCommandPrompt.png"></img>
</div>

### Right click and paste the following commands 
```
MakeCert /n "CN=Anthony Duguid" /r /h 0 /eku "1.3.6.1.5.5.7.3.3,1.3.6.1.4.1.311.10.3.13" /e "01/16/2174" /sv AnthonyDuguid.pvk AnthonyDuguid.cer 
pvk2pfx -pvk AnthonyDuguid.pvk -spc AnthonyDuguid.cer -pfx AnthonyDuguid.pfx –f
```
*Note the date format is the US standard MM/DD/YYYY
*Note the "-f" parameter is used for overwriting an existing file
 
### In the Visual Studio project properties select "Signing" click on "Select from File…" 

### Navigate to C:\Windows\System32 and select the certificate file (*.pfx) 

**To learn more about the used tools**

Makecert

http://msdn.microsoft.com/en-us/library/bfsktky3%28v=vs.80%29.aspx

Pvk2Pfx

http://msdn.microsoft.com/en-us/library/windows/hardware/ff550672%28v=vs.85%29.aspx
