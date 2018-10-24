### 외부 IP address 찾기

CLI examples

$ curl ifconfig.co => 221.141.145.2

$ http -b ifconfig.co => 221.141.145.2

$ wget -qO- ifconfig.co => 221.141.145.2


## github-mywiki search 
o https://github.com/yoonseongduk/doc/search?q=curl&type=Wikis


## github new project 만들기 ##
step1) echo '# SCRIPT - README.md 에 등록할 내용' >> README.md

step2) git init

step3) git add README.md

step4) cp -arp ../shell/initial/ .

step5) git add  initial/ 

step6) git commit -m 'commit commant' 

       git config --global user.name 'yoonseongduk'
       git config --global user.mail 'yoonseongduk@gmail.com'

step7) git push -u origin master

