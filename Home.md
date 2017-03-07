* `brew install aswcli awsebcli` on local, then follow the instructions here http://docs.aws.amazon.com/cli/latest/userguide/tutorial-ec2-ubuntu.html, using `ami-7174cd11` (`aws-elasticbeanstalk-amzn-2016.09.1.x86_64-python27-hvm-201701262326`) as the machine image
* Make sure the security group is capable of accepting incoming connections: ![image](https://cloud.githubusercontent.com/assets/23035947/23562925/7cef7730-0012-11e7-9212-09c6c05d1e38.png)
* installed nginx and copied fm config files
* Elastic BeanStalk requires that it's Rails app, `hostmanager` be publicly accessible at `http://localhost:8999`, as well as other modifications, see here: https://www.nczonline.net/blog/2012/09/14/replacing-apache-with-nginx-on-elastic-beanstalk/
*