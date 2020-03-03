docker pull一個ubuntu的image，接著先update apt-get

然後我有安裝一下vim，之後會用到吧?
有測試過container可以當虛擬機用，就算離開了檔案也會在，只要不砍掉container就好了

我是看下面這個網址
https://xenby.com/b/131-%E6%8E%A8%E8%96%A6-gitlab%E5%AE%89%E8%A3%9D%E8%88%87%E5%9F%BA%E6%9C%AC%E8%A8%AD%E5%AE%9A%E6%95%99%E5%AD%B8
照著他的步驟安裝，有一個要注意的點是
docker的ubuntu沒有sudo這個指令，所以下指令的時候我都把指令最前面的sudo給拿掉了

如果我container本來沒有設定port，現在想要弄個port怎麼辦
https://blog.yowko.com/change-container-port-mapping/

port弄好之後要怎麼設定gitlab的url呢?
有個問題是，我之前win7是用docker machine來跑docker，所以知道虛擬機的port怎麼對應，
但現在win10是用Hyper-V，怎麼辦呢?
直接下指令ipconfig就有了，
有一個虛擬基網卡 > 乙太網路卡 VirtualBox Host-Only Network
他就有ip囉~

然後照網站內容設定gitlab的url，然後下指令
gitlab-ctl reconfigure
發現跑著跑著就卡住了，下面這個網站有解決方法
https://blog.csdn.net/GX_1_11_real/article/details/79411543

但是照網站做會發現
systemctl restart gitlab-runsvdir
下這個指令的時候產生error
System has not been booted with systemd as init system (PID 1). Can't operate.
systemctl是linux剛開機時會執行的deamon > systemd的指令
鳥哥有介紹
http://linux.vbird.org/linux_basic/0560daemons.php#daemon_type_systemd
但docker不是完整的作業系統，不會有這個，我去container裡面下top指令，根本什麼deamon都沒有啊，
怎麼辦?
好上面直接做白工，卡在這裡就停了

原來gitlab已經有包好的docker image了
https://medium.com/appworks-school/%E7%B0%A1%E6%98%93%E6%95%99%E5%AD%B8-%E5%88%A9%E7%94%A8-docker-%E6%9E%B6%E8%A8%AD-gitlab-b392f75584dd

接著要從原本的gitlab import到我自己建的gitlab，因為不是公開的project，所以要在url前面附上帳號密碼，
結果原本的密碼有特殊字元所以被判斷成非正規的url而被擋掉了..............
只好改OA密碼了