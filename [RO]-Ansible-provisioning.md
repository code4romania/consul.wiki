author: @tvararu

Consul Ansible
- `ansible-playbook -v consul.yml` ruleaza 4 seturi de taskuri:
  - user.yml -> setupuieste userul de `deploy` cu shell, wheel group, password-less sudo, cheie SSH
  - system.yml -> setupuieste timezoneul, hostname, dezinstaleaza apache, instaleaza node, instaleaza vreo 20 de pachete cu apt
  - db.yml -> instaleaza si porneste postgres, creeaza useri si baze de date
  - app.yml -> ruleaza toate rolurile care tin de app setup
    - letsencrypt -> instaleaza LE, certbot, openssl, creeaza config de nginx pentru LE
    - nginx -> creeaza fisierul de vhost de nginx folosind un template, restarteaza nginx
    - folder_structure -> creeaza un folder la /home/consul/releases/{timestamp}, cloneaza proiectul pe server, creeaza un release cu git archive si tar si apoi ii face symlink in folderul de release. Creeaza toate celelalte foldere pentru loguri, config, shared, public, etc
    - ruby -> instaleaza ruby
    - rails -> ruleaza bundle in folderul de consul, muta configul de secrets si database intr-un shared folder (not sure why) dupa care le face symlink,
updateaza host config in secrets, genereaza secret_key_base, seteaza force_ssl: false, precompileaza assets, updateaza crontab (not sure why)
    - email -> seteaza setarile de smtp in rails
    - queue -> porneste delayedjob queue
    - memcached -> reporneste memcache https://galaxy.ansible.com/geerlingguy/memcached
    - timezone -> https://galaxy.ansible.com/yatesr/timezone
    - errbit -> porneste o instanta de errbit
    - specs -> ruleaza smoke tests ca totul e in regula