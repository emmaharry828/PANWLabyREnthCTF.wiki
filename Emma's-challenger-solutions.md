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



# challenger 2 solution.
Challenger2 is a windows .NET challenger. IDA pro can use for static analysis, but dnSpy is better: besides both has decompile and debug function, it does better job for object layout display: form method and property. A quick check of all method, it is straightforward to focus on key_click :), revealing the "secret piano click sequence". that is good part of dynamic analysis: with debugging mode, when you play the piano with fun, the debugger bring you attention to the right method key_click:


![](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch2/ch2-key_click.png)

At the ending of key_click method, you get rewards :): when playing the right piano piece,you found another method: do_a_thing :). it is dropper and loader: drop a mp4(Babby.mp4) and play it with micosoft media player library dll (WMPLib.DLL). When mp4 is playing, the background form looping the key :).

![](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch2/ch2-do_a_thing.png)


One funny thing I want to share: personally I think ch2 is easiest one of all the challengers, but it took me most time, almost a week for two reasons: 1. when i first submit the key, i mistakely use a "0" instead of a "O", so it fails, that lead me to think this challenger hide another key somewhere :). 2. I spend a lot time try to find the "hidden right key" in application and in dropped mp4. almost tried all Steganography Tools :). Hmm...

# challenger 3 solution.
Challenger3 is mainly focused on anti-debug and anti-vm tech. code structure is very clear, once you get entry point to main function, first you meet passwd check, in hex view you can find the passwd to go through:

![](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch3/ch3-checkPass.png)

After going through passwd check, there is a sequence of anti-debug and anti-vm check:

![](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch3/ch3-SquirtleEntry.png)

when all the check are by-passed, the right image will be generated:

![](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch3/ch3-answer-pix.png)

we can get  generated jpg file

![answer.jpg](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch3/answer.jpg)

Then save raw binary to [ch3_raw.txt](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch3/ch3_raw.txt), after clean the space and carriage,etc with code [bit_trim.py](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch3/ch3_bin_trim.py), we can translate binary to asiic with code [bin2as.py](https://github.com/emmaharry828/PANWLabyREnthCTF/blob/emmaharry828-ch3/ch3_bin2as.py)

