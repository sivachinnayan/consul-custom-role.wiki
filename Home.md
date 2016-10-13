Welcome to the consul-custom-role wiki!

[https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)


```
# The following files are been encrypted, decrypt and use it in your project.
$ansible-vault encrypt vars/consulwebserver
$ansible-vault encrypt vars/consweb
$ansible-vault encrypt hosts

$ansible-playbook consul-play.yml -i $PWD/hosts --ask-vault-pass -vvvvvv
```


>How to run consul service in the background log details of stderr/stdout to log/err files. Also use vault password file path instead of passing via command lind.
```
nohup ansible-playbook consul-play.yml -i $PWD/hosts 
--vault-password-file=/tmp/vaulpass -vvvvvv > /tmp/cus-siva.log 2>/tmp/cus-siva-err.log &

```

>How to edit encrypted files using ansible-vault?
```
ansible-vault edit vars/consweb --vault-password-file=/tmp/vaulpass 
ansible-vault edit hosts --vault-password-file=/tmp/vaulpass 
ansible-vault edit vars/consulwebserver --vault-password-file=/tmp/vaulpass 
```
