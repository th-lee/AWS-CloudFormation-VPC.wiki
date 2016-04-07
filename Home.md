Welcome to the AWS-CloudFormation-VPC wiki!

date	desc
2016-03-18	initial
2016-03-28	Security Group initial
2016-04-01	svc-dev container 통합(nexus/jenkins)
2016-04-07	svc-bh 고정아이피 할당

Type	CPU	Memory(GB)	hostname	Public IP	Private IP	OpenPort	localhost port
t2.nano	1	0.5	nara-svc-bh	52.79.154.168	10.103.112.10	SSH(2464)	
t2.small	1	2.0	nava-svc-dev		10.103.213.11	SSH(2464)	32464
						tomcat/Nexus(18080)	28080
						tomcat/Jenkins(18080)	
						Netty(8080)	38080
t2.micro	1	1.0	nara-svc-mongodb		10.103.214.10	SSH(2464)	42464
						mongodb(27017)	27017
						mongodb-web(1234)	51234
