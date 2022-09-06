```
deploy:
  only:
    - master
  script:
    - echo $ANSIBLE_VAULT_PASSWORD > .vault_password.txt
    - ansible-playbook -i ansible/staging.yml --vault-password-file .vault_password.txt
```
https://itsecforu.ru/2019/08/26/%F0%9F%92%BD-%D1%88%D0%BF%D0%B0%D1%80%D0%B3%D0%B0%D0%BB%D0%BA%D0%B0-ansible-vault-%D1%81%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82/



пример роли с паролем и gitlab ci/cd
https://medium.com/geekculture/how-to-run-an-ansible-playbook-using-gitlab-ci-cd-2135f76d7f1e

15 вещей, которые вы должны знать об Ansible
vault
https://habr.com/ru/post/306998/

Основы Ansible, без которых ваши плейбуки — комок слипшихся макарон
https://habr.com/ru/post/508762/


```bash
ansible -i invetnory/   site.yml  --limit compute -C
```

```
ansible vault https://itdraft.ru/2021/03/26/hranim-sekrety-ansible-v-hashicorp-vault/
```


1.  Наследование групп  (к примеру environment  prod,dev,test)

желаемая   
```
ansible-inventory --graph --vars
```
 [server:children]  
 * host1
 * host2
 * region  
 [region:children]  
 * dc1
 * dc2
 * environment  
 [environment:children]  
 * dev
 * test
 * prod

как сейчас использую  
 [control]  
 * node1
 * node2
 * node3  
 [compute]  
 * node4
 * node5
 * node6  
 [all:children]  
 * control
 * compute


Manage Multistage Environments  
https://github.com/Valian/ansible-multienv-base


стратегия тестирования  
https://docs.ansible.com/ansible/latest/reference_appendices/test_strategies.html


### debug

https://prefetch.net/blog/2017/07/19/debugging-ansible-playbooks-plays-and-tasks/

https://www.shellhacks.com/ansible-debug-print-variable-list-all-variables-playbook/
## docs

http://onreader.mdl.ru/MasteringAnsible.3ed/content/Ch02.html

https://www.educba.com/ansible-vault/

https://www.educba.com/ansible-lookup/

https://www.educba.com/ansible-environment-variables
# loop
https://medium.com/opsops/creating-list-in-loop-in-ansible-6924e71488ad


## vault
https://itsecforu.ru/2019/08/26/%F0%9F%92%BD-%D1%88%D0%BF%D0%B0%D1%80%D0%B3%D0%B0%D0%BB%D0%BA%D0%B0-ansible-vault-%D1%81%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82/



## multi env
https://rock-it.pl/managing-multiple-environments-with-ansible-best-practices/ (https://github.com/Valian/ansible-multienv-base/tree/master/tasks)
