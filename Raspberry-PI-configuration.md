## 4g modem
1. Download UMTSkeeper(+ sakis3g) [Link](https://github.com/daladim/umtskeeper)
2. Create run_modem.sh:
>**Huawei E392**:
>`sudo /home/pi/3g/umtskeeper --sakisoperators "USBINTERFACE='0' OTHER='USBMODEM' USBMODEM='12d1:1506' APN='CUSTOM_APN' CUSTOM_APN='internet.mts.ru' SIM_PIN='0000' APN_USER='mts' APN_PASS='mts'" --sakisswitches "--sudo --console" --devicename 'Huawei' --log --silent --nat 'no' &`

_& - background mode, can check connection in console without it_

3. Add run_modem.sh to rc.local or crontab

Links:
* [http://robocraft.ru/blog/electronics/3131.html](http://robocraft.ru/blog/electronics/3131.html)
* https://medium.com/@kotvaska/internet-for-raspbery-pi-abcc46ff24f1
* https://savepearlharbor.com/?p=202012