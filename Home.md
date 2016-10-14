Welcome to the consul-custom-role wiki!

***

Useful utility
* [http://www.json2yaml.com/](http://www.json2yaml.com/)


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


How to show documentation for different modules like for example, service, yum, apt,file

```
 $ansible-doc file
 - file: path=/etc/foo.conf owner=foo group=foo mode=0644
 - file: src=/file/to/link/to dest=/path/to/symlink owner=foo group=foo state=link
 - file: src=/tmp/{{ item.src }} dest={{ item.dest }} state=link
   with_items:
     - { src: 'x', dest: 'y' }
     - { src: 'z', dest: 'k' }
```

```
$ansible-doc service
EXAMPLES:
# Example action to start service httpd, if not running
- service: name=httpd state=started

# Example action to stop service httpd, if running
- service: name=httpd state=stopped

# Example action to restart service httpd, in all cases
- service: name=httpd state=restarted

# Example action to reload service httpd, in all cases
- service: name=httpd state=reloaded

# Example action to enable service httpd, and not touch the running state
- service: name=httpd enabled=yes

# Example action to start service foo, based on running process /usr/bin/foo
- service: name=foo pattern=/usr/bin/foo state=started

# Example action to restart network service for interface eth0
- service: name=network state=restarted args=eth0
```

```
$ansible-doc apt
EXAMPLES:
# Update repositories cache and install "foo" package
- apt: name=foo update_cache=yes

# Remove "foo" package
- apt: name=foo state=absent

# Install the package "foo"
- apt: name=foo state=present

# Install the version '1.00' of package "foo"
- apt: name=foo=1.00 state=present

# Update the repository cache and update package "nginx" to latest version using default release squeeze-backport
- apt: name=nginx state=latest default_release=squeeze-backports update_cache=yes

# Install latest version of "openjdk-6-jdk" ignoring "install-recommends"
- apt: name=openjdk-6-jdk state=latest install_recommends=no

# Update all packages to the latest version
- apt: upgrade=dist

# Run the equivalent of "apt-get update" as a separate step
- apt: update_cache=yes

# Only run "update_cache=yes" if the last one is more than 3600 seconds ago
- apt: update_cache=yes cache_valid_time=3600

# Pass options to dpkg on run
- apt: upgrade=dist update_cache=yes dpkg_options='force-confold,force-confdef'

# Install a .deb package
- apt: deb=/tmp/mypackage.deb
```

```
$ansible-doc yum
EXAMPLES:
- name: install the latest version of Apache
  yum: name=httpd state=latest

- name: remove the Apache package
  yum: name=httpd state=absent

- name: install the latest version of Apache from the testing repo
  yum: name=httpd enablerepo=testing state=present

- name: install one specific version of Apache
  yum: name=httpd-2.2.29-1.4.amzn1 state=present

- name: upgrade all packages
  yum: name=* state=latest

- name: install the nginx rpm from a remote repo
  yum: name=http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm state=present

- name: install nginx rpm from a local file
  yum: name=/usr/local/src/nginx-release-centos-6-0.el6.ngx.noarch.rpm state=present

- name: install the 'Development tools' package group
  yum: name="@Development tools" state=present

- name: install the 'Gnome desktop' environment group
  yum: name="@^gnome-desktop-environment" state=present

```

```
$ansible-doc template
EXAMPLES:
# Example from Ansible Playbooks
- template: src=/mytemplates/foo.j2 dest=/etc/file.conf owner=bin group=wheel mode=0644

# The same example, but using symbolic modes equivalent to 0644
- template: src=/mytemplates/foo.j2 dest=/etc/file.conf owner=bin group=wheel mode="u=rw,g=r,o=r"

# Copy a new "sudoers" file into place, after passing validation with visudo
- template: src=/mine/sudoers dest=/etc/sudoers validate='visudo -cf %s'

```
