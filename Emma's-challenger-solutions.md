Welcome to the PANWLabyREnthCTF wiki! PANW CTF challenger is fun, instead of using common brout force algrithm to decryption key, I design some interesting algrithyms to solve these solutions.  this wiki is used to doc the my different solutions from solutions provided by PANW researchers.
# challenger 1 solution.
**Key points for challenger1**:  
1. customalized UPX packer is used, either use PE-explor or manually unpack it in debugger.  
2. Several common anti-debug technology is applied. But static analysis alone is enough to get key. No need to dealing anti-debugging.   
3. Encoding algorithm have plus and minus operation, but still reversible due to XOR operation, so an efficient decoding calcuation is better than brute force.  

**Unpack**
***

After download first challenger AntiD.exe, which name give a guess hint it has some anti technology used. First simplely check with PEID,you will find it is packed by UPX.  

![UPX packed](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/master/upx-packed.bmp)

Another hints, you realized it is packed, by using String utility, very limited number of meaningful string and 5 API names which is common found in packers. 
 ...  
LoadLibraryA  
GetProcAddress  
VirtualProtect  
VirtualAlloc  
VirtualFree  
ExitProcess  
...
No suprise, after try UPX -d  it is not a standard UPX packer. either try other UPS unpacker or need to manually unpacked it.   
**Identify the Key**
***

After manually unpacked the executable and dump it out, then we found more function related API and meaningful string:) such as:  
...
Figure the key out: 
Well done! A+! You get a gold star!
You wrong, why you so wrong at this?
....
GetCurrentProcess
IsDebuggerPresent
CheckRemoteDebuggerPresent
InitializeSListHead
GetSystemTimeAsFileTime
GetCurrentThreadId
GetCurrentProcessId
QueryPerformanceCounter
IsProcessorFeaturePresent
TerminateProcess
SetUnhandledExceptionFilter
UnhandledExceptionFilter
GetModuleHandleW
...  
Using the "Well done! A+! You get a gold star!", with cross-reference in Ida, we found the function using to check user input password and named it "CheckPassd".
![](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch1/ch1-pwdCheck.bmp)    
**encoding logic and developing decoding procedure**
***
  
Inside CheckPassd function, we can found encrypted key stored. looking at the encrypted logic [key-encoding](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch1/challenger1-encoding.txt), the encryption process is reversiable. so write the code to decrypt the string:  
[decryption code](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch1/ch1_key.py)

