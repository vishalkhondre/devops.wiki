
# Resources
* https://automationfactory.in/devops-in-depth/
* https://try.github.io/
* https://medium.com/@javinpaul/top-10-free-courses-to-learn-git-and-github-best-of-lot-967aa314ea

# Install on Centos 8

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
* https://computingforgeeks.com/how-to-install-terraform-on-centos-linux/
1. sudo dnf -y install wget
1. TER_VER=`curl -s https://api.github.com/repos/hashicorp/terraform/releases/latest |  grep tag_name | cut -d: -f2 | tr -d \"\,\v | awk '{=};1'`
1. wget https://releases.hashicorp.com/terraform/${TER_VER}/terraform_${TER_VER}_linux_amd64.zip
1. unzip terraform_${TER_VER}_linux_amd64.zip
1. sudo mv terraform /usr/local/bin/
1. terraform version


https://16b943cc-cc10-4537-8566-a3064a01b929@api.glitch.com/git/emerald-rowan-clove

Learn Linux

https://github.com/RedHatTraining