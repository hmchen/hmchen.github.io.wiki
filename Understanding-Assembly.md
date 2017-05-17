### x86_64 register calling convention

There are 16 general purpose registers: RAX, RBX, RDX, RCX, RDI, RSP, RBP, R8 - R15

When a function is called in x64 assembly. The first six parameters are stored in registers. If there are more than six parameters, then the program's stack is used to pass in additional parameters to the function.

| Description | Register |
| --- | --- |
| First Argument | RDI |
| Second Argument | RSI |
| Third Argument | RDX |
| Fourth Argument | RCX |
| Fifth Argument | R8 |
| Sixth Argument | R9 |

An example with NSLog
```
NSString *name = @"Zoltan";
NSLog(@"Hello world, I am %@. I'm %d, and I live in %@.", name, 30, @"my father's basement");
```
can be translated to
```
RDI = @"Hello world, I am %@. I'm %d, and I live in %@.";
RSI = @"Zoltan";
RDX = 30;
RCX = @"my father's basement";
NSLog(RDI, RSI, RDX, RCX);
```
