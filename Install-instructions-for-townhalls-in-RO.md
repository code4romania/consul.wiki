You will need an Ubuntu instance with root access in order to run ansible. Current installations were done on Ubuntu 20.04 LTS.

On the remote server: 
```
ssh root@remote-server-ip-address
sudo apt-get update
```
Then install dependencies (python 3 and acl package). Installing acl package will prevent ansible error "Failed to set permissions on the temporary files Ansible needs to create when becoming an unprivileged user (rc: 1, err: chmod: invalid mode: ‘A+user:postgres:rx:allow’\nTry 'chmod --help' for more information.\n}"

```
sudo apt install python3.8
sudo apt-get install -y acl
```

## Running CONSUL installer for the Code4Romania repo

On your local machine 
```
git clone https://github.com/consul/installer.git
```

You will need to modify version of CONSUL that is being installed. This is because the code4 consul repo is based on an older consul version that the latest one. 

```
nano roles/folder_structure/tasks/main.yml
```

Modify line 25 from
` shell: "git archive 1.4.1 | /usr/bin/env tar -x -f - -C {{ first_release_dir }}" `
to the version of CONSUL your branch is based on; in this case, 
` shell: "git archive 07d331582b6404 | /usr/bin/env tar -x -f - -C {{ first_release_dir }}"`


Then proceed with the usual CONSUL install instructions as follows:

`cp hosts.example hosts` and replace remote-server-ip-address with the remote server ip, keep other settings the same


Generate a key pair on you machine
`ssh-keygen -t rsa -b 4096 -C "your_email@example.com"` and set the public key in authorized_hosts on the remote machine (root user).
If your ssh key is named something different than _id_rsa_ modify the following file: _group_vars/all_ lines 26-27
```
`ssh_public_key_path: "~/.ssh/your_key_name.pub"`
`ansible_ssh_private_key_file: "~/.ssh/your_key_name"`
```

Afterwards, run ansible playbook
```
ansible-playbook -v consul.yml -i hosts
```

## Deploy with Capistrano
Clone code4 consul repo
```
git clone https://github.com/code4romania/consul.git
```

Create a `config/deploy-secrets.yml` file
```
cp config/deploy-secrets.yml.example config/deploy-secrets.yml
```

Update `config/deploy-secrets.yml` with the remote server info
```
production:
  deploy_to: "/home/deploy/consul"
  ssh_port: "22"
  server1: remote-server-ip
  server2: xxx.xxx.xxx.xxx
  user: "deploy"
```

Update your `repo_url` in `config/deploy.rb` if it is not set already 
```
set :repo_url, 'https://github.com/code4romania/consul.git'
```

Make sure when you set your local ssh config you also set the remote ip on the hosts in the ssh config. Otherwise you will get an authorization failed error when running the `cap deploy` command.
```
Host host-alias-here remote-ip-here
    HostName remote-ip-here
    User deploy
    IdentityFile ~/.ssh/your_key_name
```

Run the deploy with 
```
cap production deploy branch=main
```

To deploy to an existing consul installation just follow the instructions in the [Deploy with Capistrano section](https://github.com/code4romania/consul/wiki/Install-instructions-for-townhalls-in-RO). It is not necessary to re-run the consul installer again for an existing installation.

## Generate certificate
Use certbot to generate a certificate. Before generating make sure to add the DNS records for the domain you will be setting. You will also need to temporarily stop nginx so that certbot can bind to port 80. 
```
sudo apt install certbot
sudo systemctl stop nginx
sudo certbot certonly --standalone --debug -d your.domain.here
```

After the certificate is generated edit the `/etc/nginx/sites-enabled/default` file with the following contents
```
upstream app {
  server unix:/home/deploy/consul/shared/tmp/sockets/puma.sock fail_timeout=0;
}

server { listen 80 default_server; listen [::]:80 default_server;
  root /home/deploy/consul/current/public;

  server_name your.domain.here;

  client_max_body_size 32M;

  location ^~ /assets/ {
    gzip_static on;
    expires max;
    add_header Cache-Control public;
  }


    listen [::]:443 ssl ipv6only=on;
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/your.domain.here/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your.domain.here/privkey.pem;
    #include /etc/letsencrypt/options-ssl-nginx.conf;
    #ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    if ($ssl_protocol = "") {
      rewrite ^   https://$server_name$request_uri? permanent;
    }


  try_files $uri/index.html $uri @app;
  location @app {
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://app;
  }
}
```

Afterwards, just restart nginx and check to see that the config is all ok.
```
sudo systemctl restart nginx
sudo systemctl status nginx
```

## Setting SMTP settings
SMTP configuration can be found and set in `/home/deploy/consul/shared/config/secrets.yml`. 