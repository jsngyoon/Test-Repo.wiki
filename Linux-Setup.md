1. Network  
10.113.69.28  
255.255.25.0  
10.113.69.1  
DNS: 10.41.128.98,165.213.246.161  
Proxy Configuration URL: http://sRnD.sec.samsung.net:8088/samsungsel.pac  

2. Proxy  
    1) /etc/profile에 추가  
export http_proxy="http://10.112.1.184:8080"  
export https_proxy="http://10.112.1.184:8080"  
export ftp_proxy="http://10.112.1.184:8080"  
export no_proxy="127.0.0.1, localhost, `echo 165.213.149.{1..255} | sed 's/ /,/g'`"  
==> sudo source /etc/profile 실행  
==> .bashrc에 source /etc/profile 추가  

   2) /etc/apt/apt.conf에 추가  
Acquire::http::proxy "http://10.112.1.184:8080/";  
Acquire::ftp::proxy "http://10.112.1.184:8080/";  
Acquire::https::proxy "http://10.112.1.184:8080/";
  
    3) 인증서 설치(http://165.213.118.100/의 Download 페이지에서 받기 가능)
    - .crt 파일을 /usr/share/ca-certificates/로 복사  
    - sudo dpkg-reconfigure ca-certificates에서 .crt 파일 선택  
    - sudo update-ca-certificates 실행 ==> /etc/ssl/certs/ca-certificates.crt에 추가됨    

    4) FireFox Preferences > Advanced > Connection > Settings > Automatic proxy configuration URL: http://sRnD.sec.samsung.net:8080/samsungsel.pac  
==> 안되서 수동 proxy설정 함(IP 주소만 입력)  

3. Synergy 설치  
    - Shift-space 한영전환을 위해 키보드 Type 변경(3)

    1) 제어판 -> 키보드 -> 하드웨어 -> 속성

    2) 드라이버 -> 드라이버 업데이트 -> 컴퓨터에서 드라이버 소프트웨어 찾아보기

    3) 컴퓨터의 장치 드라이버 목록에서 직접 선택 -> 호환 가능한 하드웨어 표시 uncheck

    4) 표준키보드 -> PC/AT 101키 호환 키보드/USB 키보드(종류 3) 선택

    5) 재부팅

4. Samba 설치  
    - sudo apt-get install samba smbfs  
    - sudo smbpasswd -a userID  
    - /etc/samba/smb.conf에 추가  
[userID]  
comment = samba dir  
path = /home/userID  
valid users = userID  
public = yes  
writable = yes  

    - sudo service smbd restart  

5. nabi 설치  
    - 설치 후 Settings > Input을 nabi로 변경  

6. Chrome 설치  
    - 설치 후 인증서 등록  

7. 비디오 드라이버 설치 후 모니터 설정  

8. Tizen 개발 환경 설치  
    1) git  
    - git config --global user.name "John Doe"  
    - git config --global user.email "xxx@yyy.zzz"  
    - git config --global http.proxy http://10.112.1.184:8080  
    - git config --global https.proxy http://10.112.1.184:8080  
    - git config --system http.sslcainfo /etc/ssl/certs/ca-certificates.crt  

    2) GBS, MIC  
    - sudo apt-get install gbs, mic  
    - ~/.gbs.conf 설정  

    3) Tizen SDK용 JRE 설치  
    - http://www.oracle.com/technetwork/java/javase/downloads/index.html  
    - tar -xvf jre-8u72-linux-i586.tar.gz  
    - sudo mkdir -p /usr/lib/jvm/jre1.8.0_72  
    - sudo mv jre1.8.0_72 /usr/lib/jvm  
    - sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jre1.8.0_72/bin/java 0  
    - sudo update-alternatives --set java /usr/lib/jvm/jre1.8.0_72/bin/java  
    - java -version  

9. GRUB
    1) sudo gedit /etc/default/grub
    2) sudo update-grub

10. 한글 (http://hochulshin.com/ubuntu-1604-hangul/)  
Ubuntu - 16.04 한글 설정 (2016-07-02)
기본으로 설치시 English만 설치되었다고 가정하고 한글 설치와 한영 전환 설정하는 것을 어떻게 하는지 알아보자.

한글 설치  
sudo apt-get install fcitx-hangul로 한글을 설치한다.
System Settings > Language Support를 실행해서 아직 완전히 설치되지 않다고 표시되는데 잠시 기다려서 모두 설치한다.
Keyboard input method system:을 ibus가 아닌 fcitx로 변경한다.
재부팅한다.

한영 전환 설정  
Shortcut 설정  
AllSettings > Keyboard > Shortcuts Tab > Typing을 선택한다.  
Switch to Next source, Switch to Previous sourc, Compose Key, Alternative Characters Key를 모두 Disabled로 선택한다. Disabled로 선택하기 위해서는 backspace를 누르면 된다.  
Compose Key의 Disabled를 길게 눌러 Right Alt를 선택한다.  
Switch to next source는 한영키를 눌러 Multikey를 선택한다. 반드시 Compose Key 설정이 먼저되어야 Multikey를 선택할 수 있다.  
AllSetting 윈도우를 닫고 상단 메뉴바 오른쪽의 입력기 선택하는 것을 본다. 키보드 표시가 된 것이 fcitx이다. fcitx아이콘을 눌러서 Configure Current Input Method를 선택한다.  
Keyboard-English(US)가 있다면 +를 눌러 Hangul을 추가한다. (Uncheck “Only Show Current Language”). Korean이 아닌 Hangul이여야 한다.  
Global Config tab에서 Trigger Input Method는 한/영키를 눌러 Multikey로 설정(왼쪽 오른쪽 모두)하고 Extrakey for trigger input method는 Disabled로 설정한다. (Mac에서는 command key이므로 대신 shift+space를 선택한다.)  
Global Config tab에서 Program > Share State Among Window > All을 선택한다.  

테스트  
log out을 한후 다시 log in을 한다.
한글/영어가 한영키로 전환되는지 확인한다.