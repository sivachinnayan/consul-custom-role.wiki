$ansible-galaxy init consul-custom-role

```
$ansible-galaxy init consul-custom-role

```

Play a ansible playbook
```
$ansible-playbook nodejs-nvm.yml -i $PWD/hosts --ask-vault-pass -vvvvvv
```

Encrypt a file using Ansible vault
```
$ansible-vault encrypt nodejs-nvm.yml
```

Decrypt a file 
```
$ansible-vault decrypt nodejs-nvm.yml

```
Edit a encrypted file

```
$ansible-vault edit nodejs-nvm.yml
```

Create a encrypted file and asks for password.

```
$ansible-vault create nodejs-nvm.yml
```


