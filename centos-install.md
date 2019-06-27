```

 USB 설치 미디어 만들기	https://access.redhat.com/documentation/ko-kr/red_hat_enterprise_linux/7/html/installation_guide/sect-making-usb-media
( ==> Fedora LiveUSB Creator로 설치 미디어 만들기 전에 rufus로 포맷한번했음)	
1) Win32DiskImager+ 특정USB1, USB2 => 검은화면 진입	
2) rufus로 포맷후 Fedora LiveUSB Creator + 특정USB1, USB2 => 정상적 부팅 진입	
	
(부팅 검은화면 문제)	https://linuxmint-installation-guide.readthedocs.io/ko/latest/boot_options.html
	
	
다운로드 -> 이미지 만들기 (Win32DiskImager + 특정 USB로 하니 안되었음)	https://suwoni-codelab.com/linux/2017/05/22/Linux-CentOS-InstallUSB/
설치과정	https://suwoni-codelab.com/linux/2017/05/22/Linux-CentOS-Install/
(보안 조치 등)	https://suwoni-codelab.com/linux/2017/05/22/Linux-CentOS-Security/
대용량 하드 인식	https://suwoni-codelab.com/linux/2017/05/22/Linux-CentOS-hdd/
	
	
전체 과정설명 깔금	https://m.blog.naver.com/PostView.nhn?blogId=zezegg123&logNo=220908814987&proxyReferer=https%3A%2F%2Fwww.google.com%2F
파티션 설명 자세함	https://server-talk.tistory.com/12
IP설정 등 자세함	https://dev18.tistory.com/1
(추가로 비슷한 내용들)	http://kplayground.blogspot.com/2017/06/centos-6x-centos-6x-installation.html
설치 도중 에러 수정!	https://algo79.tistory.com/entry/Unable-to-read-package-metadata-This-may-be-due-to-a-missing-repodata-directory-Please-ensure-that-your-install-tree-has-been-correctly-generatedㅁ
	
CentOS 6.x	https://itgameworld.tistory.com/14?category=198480
파일질라 설치	https://itgameworld.tistory.com/16?category=198480
JDK 설치	https://itgameworld.tistory.com/85?category=198480
Eclipse 설치	https://itgameworld.tistory.com/86
 => 코드 컴파일 동작 확인!	
Mysql 설치	https://dev.mysql.com/doc/mysql-repo-excerpt/5.6/en/linux-installation-yum-repo.html
	https://dev.mysql.com/doc/refman/8.0/en/linux-installation-yum-repo.html
CentOS 6.x에 Docker 설치하기	http://www.coolio.so/centos-6-x%EC%97%90-docker-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0/
(도커설치시 Centos 6과 7의 차이 p89,90)	https://www.slideshare.net/pyrasis/docker-fordummies-44424016
 => 도커이미지 복사 후 동작확인	

```

```
< Filezilla Install >  
http://shahzadlinux.blogspot.com/2017/06/how-to-install-filezilla-in-centos-67.html  
#wget http://download.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm  
#rpm -ivh epel-release-6-8.noarch.rpm

After enabling EPEL repo install FileZilla using yum.
# yum install filezilla

< Mysql Install >  
https://centos.pkgs.org/6/centos-i386/mysql-5.1.73-8.el6_8.i686.rpm.html
sudo yum localinstall mysql-5.1.73-8.el6_8.i686.rpm
sudo yum install mysql

< mysql.h install >
sudo yum install mysql-devel 

```


* 네트워크/인터넷 없이 Yum 사용하기  
https://mslee89.tistory.com/39  

* 인터넷 안되는 환경에서 리눅스 패키지들 설치 어떻게 해야할까요?   
https://okky.kr/article/400474  

* Install Docker Offline on Centos7  
https://davidwzhang.com/2018/11/17/install-docker-offline-on-centos7/  

* 인터넷 연결 안되는 서버에 MySQL 설치하기  
http://pseg.or.kr/pseg/infouse/9697  

* 하드디스크 마운트  
https://m.blog.naver.com/PostView.nhn?blogId=noorol&logNo=221042141073&proxyReferer=https%3A%2F%2Fwww.google.com%2F  


* Docker Install  
http://nareshv.blogspot.com/2013/08/installing-dockerio-on-centos-64-64-bit.html  

* 메인보드쪽 LAN card Driver 설치
https://blog.exxactcorp.com/how-to-installconfigure-intel-i219-network-adapter-in-centos-6/   
https://downloadcenter.intel.com/download/15817/Intel-Network-Adapter-Driver-for-PCIe-Intel-Gigabit-Ethernet-Network-Connections-Under-Linux-?product=71307  

* LAN card 두개 설정 위해서 /etc/sysconfig/iptables 파일에 아래 내용 추가해야함  
```
- A INPUT -m pkttype --pkt-type multicast -j ACCEPT
```

* Code Compare  
: meld > kdiff3 (diffuse? )  
https://github.com/kimduho/linux/wiki/CentOS-7-Difference-Merge-Tools  
https://fedoramagazine.org/compare-files-with-these-graphical-diff-tools-in-fedora/  


* 커널 업데이트  
https://blog.csdn.net/lsgqjh/article/details/71055850  
http://elrepo.org/tiki/tiki-index.php
```
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh http://www.elrepo.org/elrepo-release-6-8.el6.elrepo.noarch.rpm
yum --enablerepo=elrepo-kernel install kernel-lt -y
vim /etc/grub.conf
 -----> "default=0" 으로
reboot
```
===> 그러나 커널 업데이트 하면 검은화면됨 ㅠㅠ  


* Pycharm Install  
https://tutorialforlinux.com/2019/04/06/step-by-step-how-to-install-pycharm-on-centos-6-easy-guide/3/   
< error >  
```
(base) [bonos@centos9 pycharm-community]$ sudo /opt/pycharm-community/bin/pycharm.sh /usr/local/bin/pycharm
[sudo] password for bonos: 
Exception in thread "main" java.lang.UnsupportedClassVersionError: com/intellij/idea/Main : Unsupported major.minor version 52.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:808)
```


* FTP 서버 프로그램 설치   
https://m.blog.naver.com/PostView.nhn?blogId=wideeyed&logNo=221298236279&proxyReferer=https%3A%2F%2Fwww.google.com%2F  
https://goddaehee.tistory.com/73  
https://secretpoten.tistory.com/149  


* 7zip 설치 및 사용법  
https://pat.im/878  

* 하드디스크 마운트  
https://idchowto.com/?p=1806  
https://blog.hqcodeshop.fi/archives/273-GNU-Parted-Solving-the-dreaded-The-resulting-partition-is-not-properly-aligned-for-best-performance.html  

* 하드디스크 재부팅시 자동마운트  
https://m.blog.naver.com/watney0813/221017927194  

* Anaconda가상 환경에서 mysql과 django 연동   
https://niceman.tistory.com/85  (가상환경설치)  
http://modoleesi.blogspot.com/2018/01/anaconda-django-mysql.html  (django설치)  
 --> python=3.7 , 3.6에서 에러나서 결국 python=2.7에서 설치 해서 성공 (위에 두개는 참고만 하기.  결국 아래꺼 따라함)  
http://exabig.com/blog/2016/12/10/setup-django-with-mysql-on-centos-7/   ==> 결국 요기 순서 따라서 했음  
$ conda create -n django27 python=2.7 (파이선 2.7로 가상환경 만들기)  
$ conda activate django27 (가상환경 실행)  
(django27)$ pip install mysqlclient  
(django27)$ pip install django  
(django27)$ django-admin startproject mysite  (초기 설정 파일 생성 + setup.py 파일 세팅해줌)  

* Django와 mysql연동을 위한 초기 설정  
http://jeonghwan-kim.github.io/%EA%B8%B0%EC%A1%B4-mysql%EC%97%90-%EC%9E%A5%EA%B3%A0-%EC%96%B4%EB%93%9C%EB%AF%BC-%EB%B6%99%EC%9D%B4%EA%B8%B0/  
$ python manage.py createsuperuser   (유저설정)  
$ python manange.py runserver  
$ python manage.py inspectdb > ./hell0_app/models.py  (mysql DB내용 table을 models.py 파일에 불러오기)  
$ python manage.py makemigrations hello_app   (.pyc 파일을 지우면 migrate 잘됨)  
$ python manage.py migrate hello_app
$ python manage.py runserver   ( --> DB내용 업데이트 되어있음   )   

