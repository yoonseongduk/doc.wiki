### 외부 IP address 찾기

CLI examples

    $ curl ifconfig.co => 221.141.145.2
    $ http -b ifconfig.co => 221.141.145.2
    $ wget -qO- ifconfig.co => 221.141.145.2


## MY default IP address get

    ip route get 8.8.8.8 
    ==> 8.8.8.8 via 192.168.200.1 dev ens18  src 192.168.200.163

    ip route get 8.8.8.8 | awk '/8.8.8.8/ {print $7}'
    ==> 192.168.200.163

## github-mywiki search 
    o https://github.com/yoonseongduk/doc/search?q=curl&type=Wikis


## github new project 만들기 ##

    step1) echo '# SCRIPT - README.md 에 등록할 내용' >> README.md
    
    step2) git init
     
    step3) git add README.md
    
    step4) cp -arp ../shell/initial/ .
    
    step5) git add  initial/ 
    
    step5-1) initial/ 내에 file 을 추가하거나 update 한경우 ## GIT update ##
           git add initial/
           git status          ## git add 된 결과 확인 ##
    
    step6) git commit -m 'commit commant' 
           git config --global user.name  'yoonseongduk'
           git config --global user.email 'yoonseongduk@gmail.com'
   
    step7) git push -u origin master
           a
           a


## GPT  

    GPT = GUID Partition Table (2TB 이상의 file)
    Boot-volume 이 GPT 이면 UEFI mode 로 boot-mode 를 변경하여야 한다. 
    GUID - Globally Unique IDentifier
    UUID - Universally Unique IDentifier (서로 동의어로 간주함 GUID = UUID )

    MBR : GPT = fdisk : gdisk 

### GPT partition 생성 

    # parted /dev/sdb
    # print
      => Partition Table: msdos
    # mklabel gpt 
    # print 
      => Partition Table: gpt  
    # quit

    # fdisk -l /dev/sdb  
     => WARNING: GPT (GUID Partition Table) detected on '/dev/sdb' ! The util fdisk doesn't support GPT, Use GNU parted ..
     => WARNING: fdisk GPT support is currently new, and therefore in an experimental phase. Use at your own discretion.; Welcome to fdisk (util-linux 2.23.2).

### dd command 

zero copy 1GB 

    dd if=/dev/zero of=/app_data/testfile.txt bs=4096K count=256     ## 1 GB ##
    dd if=/dev/zero of=/app_data/testfile.txt bs=1025K count=1024    ## 1 GB ##


ascii < -- > ebcdic convert

    dd if=textfile.ebcdic of=textfile.ascii conv=ascii  ## from EBCDIC to ASCII ##
    dd if=textfile.ascii of=textfile.ebcdic conv=ebcdic ## from ASCII to EBCDIC ##


upper case < -- > lower case

    dd if=~/file10 of=~/file20 conv=ucase  ## upper case ##
    dd if=~/file20 of=~/file30 conv=lcase  ## lower case ## 
    