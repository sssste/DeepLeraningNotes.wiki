- 安装显卡驱动
- 安装xserver-xorg和对应驱动(不能先安装xrdp，会卸载sddm!!!)  
```sudo apt install  xserver-xorg```  
```sudo apt install xserver-xorg-input-all```
- 最后安装xrdp  
```sudo apt install xrdp```
- Done! 试试用本地的KRDC软件连接```127.0.0.1:3389```