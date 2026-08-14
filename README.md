# Домашнее задание к занятию "Ansible. Часть 2" - `Фролов Матвей`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1.1
---
- name: PLAYBOOK 1
 hosts: webservers
 become: yes
 tasks:

 - name: Creates directory
   file:
     path: /home/tim/lesson/ansible/kafka
     state: directory
     mode: '0755'

 - name: Downloads & Extract archive
   unarchive:
     src: https://archive.apache.org/dist/kafka/2.6.3/kafka-2.6.3-src.tgz
     dest: /home/tim/lesson/ansible/kafka
     remote_src: yes
...
### Задание 1.2
---
- name: PLAYBOOK 2
  hosts: webservers
  become: yes
  tasks:

  - name: Install tuned
    yum:
      name: tuned
      state: present

  - name: Start tuned
    service:
      name: tuned
      state: started
      enabled: yes
### Задание 1.3
# Изменяем приветствие системы motd
---
- name: PLAYBOOK 3
 hosts: webservers
 become: yes
 vars:
   greeting: CentOs-7
 tasks:
   - name: Changing the greeting of the motd system
     copy:
       content: "Welcome to the system {{ greeting }}."
       dest: /etc/motd
...

### Задание 2
# Изменяем приветствие системы motd
---
- name: PLAYBOOK 3
 hosts: webservers
 become: yes

 tasks:
   - name: Changing the greeting of the motd system
     copy:
       content: "{{ ansible_facts.fqdn }} {{ ansible_facts.default_ipv4.address }} wishes a good day to the system administrator."
       dest: /etc/motd
...
### Задание 3
---
- name: PLAY 1 
  hosts: webservers
  become: yes
  roles:
  - myrole
