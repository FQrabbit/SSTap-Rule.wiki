在你的电脑`C:\Windows\System32\drivers\etc\hosts`这个文件  
加入这几个hosts，屏蔽掉几个广告域名(好像有一个是google访问统计  
`8.8.8.8 adservice.google.com`  
`8.8.8.8 pagead2.googlesyndication.com`  
`8.8.8.8 googleads.g.doubleclick.net`  
`8.8.8.8 www.google-analytics.com`  
`8.8.8.8 www.wynmd.club`  
保存

重启 SSTap

再看看内存占用会不会得到缓解~
  
  
  
SSTap的广告貌似走`IE代理设置`，如果你的打开了`IE代理设置`走你的`隧道`，可能`hosts`方法会无效🌚