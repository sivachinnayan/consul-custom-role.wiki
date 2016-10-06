Welcome to the consul-custom-role wiki!

[https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)


```
# The following files are been encrypted, decrypt and use it in your project.
$ansible-vault encrypt vars/consulwebserver
$ansible-vault encrypt vars/consweb
$ansible-vault encrypt hosts

$ansible-playbook consul-play.yml -i $PWD/hosts --ask-vault-pass -vvvvvv
```