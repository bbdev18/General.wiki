Ansible Getting Started:
https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-ubuntu-20-04

`ansible server1 -m ping --ask-pass`
ubuntu

`ansible localhost -a "df -h" -u root`

`ansible server1 -a "df -h" -u root --ask-pass`

`ansible openstack1:localhost -a "df -h"`

`ansible-playbook test.yml`

"https://github.com/ansible/ansible/issues/19584

I was getting the same problem:
```
$ ansible local -m ping
127.0.0.1 | UNREACHABLE! => {
""changed"": false,
""msg"": ""Failed to connect to the host via ssh: Permission denied (publickey,password).\r\n"",
""unreachable"": true
}
```
Solved the issue by installing sshpass using command:

`sudo apt-get install sshpass`

After installng sshpass, I executed this command:

`ansible local -m ping --ask-pass`
```
SSH password:
127.0.0.1 | SUCCESS => {
""changed"": false,
""ping"": ""pong""
}
```
Hope this helps!!!"

https://faun.pub/writing-simple-ansible-playbook-4458d83cedbb

https://phoenixnap.com/kb/ansible-playbook

https://docs.nvidia.com/networking-ethernet-software/knowledge-base/Configuration-and-Usage/Automation/Ansible-Simple-Playbook-Example-with-an-FRR-Template/

https://www.guru99.com/ansible-tutorial.html

### LocalHost Connection:

https://www.middlewareinventory.com/blog/run-ansible-playbook-locally/

https://gist.github.com/alces/caa3e7e5f46f9595f715f0f55eef65c1

https://askto.pro/question/how-to-connect-to-ansible-localhost

