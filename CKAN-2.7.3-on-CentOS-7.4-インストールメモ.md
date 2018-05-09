前提：  
CentOS7.4を最小構成でインストール  
SELinuxをdisable  
テスト環境なのでfirewalldを止めています  

1. パッケージインストール  
`yum -y install emacs git epel-release`   
`yum -y groupinstall base "Development tools"`  
標準でインストールするとPostgreSQL9.2がインストールされるのでyumから外す  
`emacs -nw /etc/yum.repos.d/CentOS-Base.repo`  
[base]と[update]の最後の行に以下を追記  
> exclude=postgresql*