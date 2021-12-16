## Config các file sip.conf, extensions.conf, voiceemail.conf

Đi tới vị trí chứa asterisk:

```
 cd /etc/asterisk
```

Backup dữ liệu:

```
 sudo mv sip.conf sip.conf.backup
 sudo mv extensions.conf extensions.conf.backup
 sudo mv voiceemail.conf voiceemail.conf.backup
```

Tạo file mới (nội dung giống các file bên trên):

```
sudo nano sip.conf
sudo nano extensions.conf
sudo nano voiceemail.conf
```

File sip.conf

```
[general]
context=internal
allowguest=no
allowoverlap=no
bindport=5060
bindaddr=0.0.0.0
srvlookup=no
disallow=all
allow=ulaw
alwaysauthreject=yes
canreinvite=no
nat=yes
session-timers=refuse
localnet=192.168.0.0/255.255.255.0

[7001]
type=friend
host=dynamic
secret=7001
context=internal

[7002]
type=friend
host=dynamic
secret=7002
context=internal
```

File extensions.conf

```
[internal]
exten => 7001,1,Answer()
exten => 7001,2,Dial(SIP/7001,60)
exten => 7001,3,Playback(vm-nobodyavail)
exten => 7001,4,VoiceMail(7001@main)
exten => 7001,5,Hangup()

exten => 7002,1,Answer()
exten => 7002,2,Dial(SIP/7002,60)
exten => 7002,3,Playback(vm-nobodyavail)
exten => 7002,4,VoiceMail(7001@main)
exten => 7002,5,Hangup()

exten => 8001,1,VoicemailMain(7001@main)
exten => 8001,2,Hangup()

exten => 8002,1,VoicemailMain(7002@main)
exten => 8002,2,Hangup()

```

File voicemail.conf

```
[main]
7001 => 7001

7002 => 7002

```

Đối với deploy cần thêm dòng sau vào sip.conf

```
  externip=3.138.198.148 (Public IPv4 address của Instances)
```

Chạy asterisk

```
  sudo asterisk -rvv

  Asterisk 18.1.1, Copyright (C) 1999 - 2018, Digium, Inc. and others.
 Created by Mark Spencer markster@digium.com
 Asterisk comes with ABSOLUTELY NO WARRANTY; type 'core show warranty' for details.
 This is free software, with components licensed under the GNU General Public
 License version 2 and other licenses; you are welcome to redistribute it under
 certain conditions. Type 'core show license' for details.
 Running as user 'asterisk'
 Running under group 'asterisk'
 Connected to Asterisk 18.1.1 currently running on asterisk (pid = 107650)
 asterisk*CLI>
```

reload sip của asterisk

```
  reload
```

Chạy chan_sip.so

```
  module load chan_sip.so
```

Kiểm tra các đầu số:

```
  sip show peers
```



