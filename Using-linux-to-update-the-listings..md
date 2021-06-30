Let's utilize Linux and keep the lists updated.
```
apt-get update
apt-get install software-properties-common git screen -y
add-apt-repository ppa:longsleep/golang-backports -y
apt-get install golang-go -y
git clone https://github.com/complexorganizations/content-blocker
cd content-blocker
screen -S content-blocker-screen
go build .
./content-blocker -update -validation
```
Help i am getting the `too many open files` error.
```
echo "* soft nofile 51200
* hard nofile 51200
root soft nofile 51200
root hard nofile 51200" >> /etc/security/limits.conf
ulimit -n 51200
```