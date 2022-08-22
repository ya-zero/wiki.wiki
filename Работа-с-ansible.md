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
