## 4g modem
1. Download  [UMTSkeeper](https://github.com/daladim/umtskeeper)(+ sakis3g)
2. Create _run_modem.sh_:
>**Huawei E392**:
```
sudo /home/pi/3g/umtskeeper --sakisoperators "USBINTERFACE='0' OTHER='USBMODEM' USBMODEM='12d1:1506' APN='CUSTOM_APN' CUSTOM_APN='internet.mts.ru' SIM_PIN='0000' APN_USER='mts' APN_PASS='mts'" --sakisswitches "--sudo --console" --devicename 'Huawei' --log --silent --nat 'no' &
```

_& - background mode, can check connection in console without it_

3. Add _run_modem.sh_ to _rc.local_ or _crontab_

Links:
* [http://robocraft.ru/blog/electronics/3131.html](http://robocraft.ru/blog/electronics/3131.html)
* https://medium.com/@kotvaska/internet-for-raspbery-pi-abcc46ff24f1
* https://savepearlharbor.com/?p=202012

## .NET Core
1. Download latest Runtime/SDK from https://dotnet.microsoft.com/download/dotnet-core
2. Unzip to _dotnet-arm_
2. Add to PATH:
```
export DOTNET_ROOT=$HOME/dotnet-arm
export PATH=$PATH:$HOME/dotnet-arm
```

3. Auto adding in file _.profile_ or _/etc/profile_:
```
# set .NET Core
export DOTNET_ROOT=/home/pi/dotnet-arm
export PATH=$PATH:/home/pi/dotnet-arm
```
4. Check .NET: `dotnet --info`

Links:
* https://edi.wang/post/2019/9/29/setup-net-core-30-runtime-and-sdk-on-raspberry-pi-4

Hi-Link eth1 192.168.8.*