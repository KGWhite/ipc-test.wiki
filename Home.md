Welcome to the ipc-test wiki!

# Reference:

* 介紹：[AIdrifter CS 浮生筆錄 - Linux IPC And Mulit-thread](https://hackmd.io/@iST40ExoQtubds5LhuuaAw/HkCSnQUfQ)
* 影片：[TCP/IP 网络通信之 Socket 编程入门](https://www.youtube.com/watch?v=ST6WLZFSHXs&ab_channel=%E5%A5%87%E4%B9%90%E7%BC%96%E7%A8%8B%E5%AD%A6%E9%99%A2)
* PHP
  * [PHP 中最快的 IPC (Fastest IPC in PHP)](https://tw.coderbridge.com/questions/e078d22a547d461bb3bf38f8a1ae3525)
  * [一起聊聊PHP SOCKET程式設計(附詳解)](https://tw511.com/a/01/35822.html)
* Python
  * [安裝Python3.6 & Pip3 On CentOS 7 ](https://jovepater.com/article/python3-pip3-on-centos-7-installation/)
  * [Python基於Socket實現簡易多人聊天室](https://iter01.com/562533.html)
  * [How to Install Python 3.10 (or 3.11) on CentOS](https://linuxstans.com/how-to-install-python-centos/)
  * [極簡說明Multi-thread/Multi-process、CPU-bound/IO-bound和GIL](https://www.ycc.idv.tw/multithread-multiprocess-gil.html?fbclid=IwAR1HRnvjgwH_RzmNXLQYuruOD3xUqhyNmrp1Tg9umA1Id-EaeU6XhPKTg7g)
  * [python3.7安装， 解决pip is configured with locations that require TLS/SSL问题](https://blog.csdn.net/lkgCSDN/article/details/84403329)
  * [[Python] 小知識：== 和 is 的差異](https://clay-atlas.com/blog/2020/08/04/python-cn-equal-is-difference/)
    * == 值相等，is 記憶體位置相同
    * cmd 下 兩個變數賦予相同數值，記憶體位置會不同，is 會回傳 false (有例外如下) 
    * 變數賦值若在 -5 ~ 256，都是固定的記憶體位址
    * 寫好後再由直譯器 (Interpreter) 執行，會經過優化，即便超過 256 仍會指向同一個記憶體位置