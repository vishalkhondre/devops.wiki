# Using Ansible - Establish connection with Windows VM 
## # In ansible hosts file
* ansible_user=aa
* ansible_password=aaaa
* ansible_connection=winrm
* ansible_winrm_server_cert_validation=ignore
* ansible_winrm_port=5985
* ansible_winrm_transport=basic

## # Run below command on Windows VM
winrm set winrm/config/service/path '@{Basic="true"}'