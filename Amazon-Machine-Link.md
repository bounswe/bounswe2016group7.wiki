[Amazon Machine Link](http://ec2-52-37-74-4.us-west-2.compute.amazonaws.com:8080/homework/Home)

[To see our database connection is working](http://ec2-52-37-74-4.us-west-2.compute.amazonaws.com:8080/homeworkYunus/search)


mysql root password: 
group7


tomcat anasayfa:
http://ec2-52-37-74-4.us-west-2.compute.amazonaws.com:8080/


ssh komutu:
chmod 400 Group7.pem  
ssh -i "Group7.pem" ubuntu@ec2-52-37-74-4.us-west-2.compute.amazonaws.com






Public DNS:
ec2-52-37-74-4.us-west-2.compute.amazonaws.com


Public IP:
52.37.74.4

pscp -i Group7.ppk homework.war ubuntu@ec2-52-37-74-4.us-west-2.compute.amazonaws.com:/home/ubuntu/homework.war


jre version = jre 1.8.0_91