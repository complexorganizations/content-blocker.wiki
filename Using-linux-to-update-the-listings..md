Let's utilize Linux and keep the lists updated.
```
apt-get update && \
apt-get install software-properties-common git -y && \
add-apt-repository ppa:longsleep/golang-backports -y && \
apt-get install golang-go -y && \
git clone https://github.com/complexorganizations/content-blocker && \
cd content-blocker && \
go build . && \
./content-blocker -update -validation
```
