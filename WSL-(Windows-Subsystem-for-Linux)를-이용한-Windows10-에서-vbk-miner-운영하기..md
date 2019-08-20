Welcome to the fm2l-veriblock wiki!

WSL 설치.

1.  https://webdir.tistory.com/541

 - 제어판 > 프로그램 > 프로그램 및 기능 - Windows 기능 켜기/끄기'를 선택하고 Linux용 Windows 하위 시스템
 - POWERSHELL
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

 - 리눅스 배포판 선택 및 설치
   Microsoft Store로 이동해서 ubuntu1804 선택 설치.

2. github 에서 veriblock download 및 실행화일 설정

```
  git clone https://github.com/trustcoinmining/fm2l-veriblock/

```
  다운로드.

3. 윈도우즈 기동시 자동 시작 설정.
https://memory.today/dev/26
  - add created account to sudoers
  - sudo nano /etc/sudoers

```
tfarm ALL=NOPASSWD: ALL
```


**startminevbk.bat** 만들어서 Win KEY + R "shell:startup" 폴더 열고, 여기에 startminevbk.bat 을 카피

COM4 -> /dev/ttyS4 , COM5 -> /dev/ttyS5

```
start bash -c "cd ~tfarm/fm2l-veriblock/ && ./runveri.sh vbk.luckypool.io:9501 V6hhHVMxdcRzfT2rNFr1kmVq86riun FM2w1 /dev/ttyS4 "

start bash -c "cd ~tfarm/fm2l-veriblock/  && ./runveri.sh vbk.luckypool.io:9501 V6hhHVMxdcRzfT2rNFr1kmVq86riun FM2w2 /dev/ttyS5 "

start bash -c "cd ~tfarm/fm2l-veriblock/  && ./runveri.sh vbk.luckypool.io:9501 V6hhHVMxdcRzfT2rNFr1kmVq86riun FM2w3 /dev/ttyS6 "

start bash -c "cd ~tfarm/fm2l-veriblock/  && ./runveri.sh vbk.luckypool.io:9501 V6hhHVMxdcRzfT2rNFr1kmVq86riun FM2w4 /dev/ttyS7 "

```
batch file을 만들어서 사용.

cp210x 관련 드라이브 : WSL 에서 제대로 시리얼이 접속안될때, 
아래를 참조

C:\Users\%USERNAME%\AppData\Local\Packages\CanonicalGroupLimited.UbuntuonWindows_79rhkp1fndgsc\LocalState\rootfs\

https://dkeemin.com/wslwindows-subsystem-for-linux%EC%97%90%EC%84%9C-serial-port-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0/

https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers



그외, 우분투 서브시스템 설치 디렉토리 경로.
https://blog.inidog.com/p/201901132508

