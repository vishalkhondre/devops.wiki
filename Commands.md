* ansible_user=aa
* ansible_password=aaaa
* ansible_connection=winrm
* ansible_winrm_server_cert_validation=ignore
* ansible_winrm_port=5985
* ansible_winrm_transport=basic


winrm set winrm/config/service/path '@{Basic="true"}'