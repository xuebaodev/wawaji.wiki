## 安卓版指令文档完全兼容串口版的协议。只是加上了它自己特有的步骤。

### [指令]保存本机IP地址到娃娃机主板-以方便在小液晶屏上查看
Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0d），0x39,num1,num2,num3,num4, [校验位1]}

### [指令]保存用户ID号到娃娃机主板-以方便在小液晶屏上查看此机器所属用户
Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x19），0x3a,num1,num2,num3,num4, num5,num6, num7, num8, num9, num10, num11, num12, num13, num14, num15, num16, [校验位1]}

### [指令]保存MAC到娃娃机主板-以方便在小液晶屏上查看
Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x15），0x3f,num1,num2,num3,num4,num5,num6, num7,num8,num9,num10,num11,num12,[校验位1]}

<br>Num1到num12是娃娃机接收到的mac地址

### [指令]保存配置服务器IP地址到娃娃机主板--20180204修改为配置服务器IP
Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0f），0x40, num1, num2, num3, num4, num5,num6,[校验位1]}

### 从娃娃机读取配置服务器IP和端口--20180204修改为返回码是0x42
[指令]Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x09），0x3C,[校验位1]}
<br>[返回]Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0f），0x42, num1, num2, num3, num4, num5,num6, [校验位1]} 
<br>Num1到num4为娃娃机接收到的IP地址，num5*256+num6为端口号

### [通知]娃娃机主板发送配置服务器IP和端口给安卓板
Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0f），0x42, num1, num2, num3, num4, num5,num6, [校验位1]} 
<br>应用场景：当用户通过娃娃机设置了配置服务器IP地址时。安卓版收到此命令，保存并重连接到新的配置服务器。
----20180204 之所以是配置服务器IP，是因为，安卓版可以通过配置服务器去配置其他参数包括应用服务器。

### [通知]服务器发送重启命令给安卓板----20180204 add
Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0f），0x88, [校验位1]} 
<br>应用场景：当服务器检测到某个摄像头没有流的时候，可以发送此命令要求安卓板重启以便摄像头正常工作。这通常是因为拔插了摄像头，或者摄像头线路因为频繁移动导致老化折断，接触不良导致断流。这时候，必须重启安卓版才有可能解决问题，如果是线路接触不良，则不可以解决。这种问题适用于偶发的摄像头掉线。

