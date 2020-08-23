Install ipset devel package first in A3 server

yum install ipset-devel



[root@A3-9 lib64]# ll|grep libipset
lrwxrwxrwx 1 root root 18 Apr 25 04:53 libipset.so -> libipset.so.11.1.0
lrwxrwxrwx. 1 root root 18 Apr 16 03:25 libipset.so.11 -> libipset.so.11.1.0
-rwxr-xr-x. 1 root root 161160 Nov 28 20:46 libipset.so.11.1.0
[root@A3-9 lib64]# pwd
/usr/lib64
[root@A3-9 lib64]#

ln -s libipset.so.11 libipset.so.3



build the 'dlv', pls set up the correct GOPATH first
git clone https://github.com/derekparker/delve.git

mkdir -p $GOPATH/src/github.com/derekparker

cp -r delve $GOPATH/src/github.com/derekparker

cd $GOPATH/src/github.com/derekparker/delve

make install

[cchen@nms-cchen delve]$ make install
go install "-ldflags=-X main.Build=85e4ba439cf0b206f5b63836b166cffe9516312e" github.com/derekparker/delve/cmd/dlv

cd $GOBIN

[cchen@nms-cchen gobin]$ ll
total 14764
-rwxrwxr-x 1 cchen cchen 15118311 Nov 27 19:00 dlv

copy the 'dlv' to target A3 in folder '/usr/local/bin'

2. compile your application follow bellow described flags.

Allow Delve to compile your application: 
dlv debug --headless --listen=:2345 --api-version=2
Or compile the using one of these commands: 
go build -gcflags "all=-N -l" github.com/app/demo
for Go 1.10 or later

go build -gcflags "-N -l" github.com/app/demo
for Go 1.9 or earlier
and then run it via Delve with the following command: 
dlv --listen=:2345 --headless=true --api-version=2 exec ./demo

For a3-ama plugin:

change the makefile as below:



_pfhttpd:
cd caddy/caddy/caddy && \
go build -gcflags "all=-N -l" && \
cd - && \
mv caddy/caddy/caddy/caddy ${NAME}

copy the 'pfhttpd' to target A3 server to replace one in '/usr/local/pf/sbin/'

please stop below service by systemctl first
pfcmd service stop api-frontend  httpd.dispatcher pfsso pfipset a3-ama
[root@test-a3 ~]# ps aux|grep pfhttpd
root 1585 0.1 0.1 538656 14084 ? Ssl Nov23 11:33 /usr/local/pf/sbin/pfhttpd -conf /usr/local/pf/conf/caddy-services/api.conf -log-name api-frontend
root 1588 0.1 0.1 480260 10268 ? Ssl Nov23 16:18 /usr/local/pf/sbin/pfhttpd -conf /usr/local/pf/conf/caddy-services/httpdispatcher.conf -log-name httpd.dispatcher
root 1596 0.0 0.0 535488 5452 ? Ssl Nov23 4:51 /usr/local/pf/sbin/pfhttpd -conf /usr/local/pf/conf/caddy-services/pfipset.conf -log-name=pfipset
root 1623 0.0 0.0 433260 2292 ? Ssl Nov23 0:02 /usr/local/pf/sbin/pfhttpd -conf /usr/local/pf/conf/caddy-services/pfsso.conf -log-name pfsso
root 27457 0.0 0.2 692464 19592 ? Ssl Nov27 1:10 /usr/local/pf/sbin/pfhttpd -conf /usr/local/pf/conf/caddy-services/a3-ama.conf -log-name a3-ama




3. start your application using Delve as bellow.

pfcmd service start api-frontend  httpd.dispatcher pfsso pfipset 

use command

'/usr/local/bin/dlv --listen=10.155.20.114:2345 --headless=true --api-version=2 exec /usr/local/pf/sbin/pfhttpd -- -conf /usr/local/pf/conf/caddy-services/a3-ama.conf -log-name a3-ama'

to start the a3-ama 



[root@a3-test ~]# /usr/local/bin/dlv --listen=10.155.20.114:2345 --headless=true --api-version=2 exec /usr/local/pf/sbin/pfhttpd -- -conf /usr/local/pf/conf/caddy-services/a3-ama.conf -log-name a3-ama
API server listening at: 10.155.20.114:2345




connect to the target A3 server

[root@a3-test ~]# /usr/local/bin/dlv --listen=10.155.20.114:2345 --headless=true --api-version=2 exec /usr/local/pf/sbin/pfhttpd -- -conf /usr/local/pf/conf/caddy-services/a3-ama.conf -log-name a3-ama
API server listening at: 10.155.20.114:2345
init a3-api.
Activating privacy features... done.
Using configuration set log level: INFO
http://:10000 (only accessible on this machine)




Cairong Chen > delve configuration - a debugger for the Go programming language > Screenshot.png

Cairong Chen > delve configuration - a debugger for the Go programming language > Screenshot-1.png



4. open the port 2345 in target A3 server

vi /usr/local/pf/conf/iptables.conf

### INPUT ###
:INPUT DROP [0:0]
# accept loopback stuff
-A INPUT --in-interface lo --jump ACCEPT
# accept anything related
-A INPUT --match state --state ESTABLISHED,RELATED --jump ACCEPT
# Accept Ping (easier troubleshooting)
-A INPUT --protocol icmp --icmp-type echo-request --jump ACCEPT

#----
-A INPUT -p tcp --dport 2345 -j ACCEPT




pfcmd service iptables restart





5.utilities scripts



files





updated scripts:



