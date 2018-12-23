Welcome to the MeanStackDockerAwsApp wiki!
# Infra creation
1) clone the latest code
2) update below file with required values
  **MeanStackDockerAwsApp/infra/group_vars/all**
   sample entries:
* 1. region: ap-south-1
* 1. instance_type: t2.nano
* 1. keypair: nitish-ec2 # pem file name
* 1. ami: ami-0d773a3b7bb2bb1c1  # Ubuntu 18.04 LTS
* 1. project_name: meanapp
* 1. env: staging
* 1. app_code_user: "ubuntu" # remote user
* 1. hoststring: "ansible_ssh_user=ubuntu ansible_ssh_private_key_file=../../aws-private.pem"
* 1. hostpath: "{{playbook_dir}}/hosts"
* 1. app_code: "/tmp/MeanStackDockerAwsApp/app"
* 1. git_cmd: "git clone https://github.com/nitishvu/MeanStackDockerAwsApp.git"

3)add aws credtials to below file
cat ~/.aws/credentials
[default]
aws_access_key_id =
aws_secret_access_key =
4) create ec2 instance and deploy mean app docker
   a)cd MeanStackDockerAwsApp/infra
   b)ansible-playbook  site.yml
  


