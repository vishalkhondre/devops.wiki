
# Resources
* https://automationfactory.in/devops-in-depth/
* https://try.github.io/
* https://medium.com/@javinpaul/top-10-free-courses-to-learn-git-and-github-best-of-lot-967aa314ea

# Centos 8

# Install Maven
1. wget https://mirrors.estointernet.in/apache/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
1. tar -xvf apache-maven-3.6.3-bin.tar.gz
1. mv apache-maven-3.6.3 /opt/maven
1. ln -s /opt/maven/bin/mvn /usr/bin/mvn

# Install Jenkins
1. https://linuxize.com/post/how-to-install-jenkins-on-centos-7/
1. https://pkg.jenkins.io/redhat-stable/

# Install Ansible
1. sudo dnf -y install python3-pip 
1. sudo pip3 install --upgrade pip
1. sudo dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
1. sudo dnf install  --enablerepo epel-playground  ansible

# Install Terraform
1. sudo dnf -y install wget