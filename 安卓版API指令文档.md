## 安卓版指令文档完全兼容串口版的协议。只是加上了它自己特有的步骤。

### [指令]保存本机IP地址到娃娃机主板-以方便在小液晶屏上查看
<br>Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0d），0x39,num1,num2,num3,num4, [校验位1]}

### [指令]保存用户ID号到娃娃机主板-以方便在小液晶屏上查看此机器所属用户
<br>Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x19），0x3a,num1,num2,num3,num4, num5,num6, num7, num8, num9, num10, num11, num12, num13, num14, num15, num16, [校验位1]}

### [指令]保存MAC到娃娃机主板-以方便在小液晶屏上查看
<br>Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x15），0x3f,num1,num2,num3,num4,num5,num6, num7,num8,num9,num10,num11,num12,[校验位1]}

<br>Num1到num12是娃娃机接收到的mac地址

### [指令]保存应用服务器IP地址到娃娃机主板
<br>Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0f），0x40, num1, num2, num3, num4, num5,num6,[校验位1]}

### 从娃娃机读取应用服务器IP和端口
<br>[指令]Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x09），0x3C,[校验位1]}
<br>[返回]0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x015），0x3c,num1，num2，num3，num4，num5,num6,[校验位1]
<br>Num1到num4为娃娃机接收到的IP地址，num5*256+num6为端口号

### [通知]娃娃机主板发送应用服务器IP和端口给安卓板
<br>Buff[]={0XFE，pid/255，pid%255,~ Buff[0]，~ Buff[1]，~ Buff[2],（Length=0x0f），0x42, num1, num2, num3, num4, num5,num6, [校验位1]} 
<br>应用场景：当用户通过娃娃机设置了应用服务器IP地址时。安卓版收到此命令，保存并重连接到新的应用服务器