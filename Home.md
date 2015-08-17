#install mongodb in linux(ec2)
<http://qiita.com/yoh-nak/items/f0c429f10347ae7ec98b>  
$ sudo vim /etc/yum.repos.d/10gen.repo  
[10gen]  
name=10gen Repository  
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64  
gpgcheck=0  
enabled=1  

#mongo hadoop connector setup  
<https://masteringmean.com/lessons/627-Integration-of-MongoDB-and-Hadoop>  
copy the necessary jar files to under directory  
$HADOOP_HOME/share/hadoop/common  