# インストール
## CentOS 6.3
1. 
```bash
yum update -y
curl -L git.io/nodebrew | perl - setup
```
2. 追記して適用
```bash
vim ~/.bash_profile
```
```bash
export PATH=$HOME/.nodebrew/current/bin:$PATH
```
```bash
source ~/.bash_profile
```
3. nodebrew導入完了
```bash
nodebrew -v
```
4. 最新のNode.jsをインストール
```bash
nodebrew install-binary stable
nodebrew use stable
```
5. node導入完了
```bash
node -v
npm -v
npx -v
```