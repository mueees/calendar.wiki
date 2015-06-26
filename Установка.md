**Windows**

* Установить [Vagrant](http://www.vagrantup.com/downloads)
* [Добавить](http://docs.vagrantup.com/v2/providers/basic_usage.html) 'precise64' box:  
`vagrant box add precise64 http://files.vagrantup.com/precise64.box`
* запуск vagrant  
`vagrant up`  
`vagrant ssh`
* npm для сервера  
`cd /vagrant/server/;`  
`npm i;`
* npm для клиента  
`cd /vagrant/server/applications/account/client;`    
`npm i;`
* dev сборка клиента  
`grunt debug;`

**Linux**  
* Установить mongodb  
* Установить npm зависимости

**Launch DEV**

```
export NODE_ENV=development
export NODE_PATH=/vagrant/server
```

```
cd /vagrant/server/applications/oauth-server/services/api
pm2 start index.js --name oauth-server

cd /vagrant/server/applications/account/server/services/api
pm2 start index.js --name account-api

cd /vagrant/server/applications/test/services/api
pm2 start index.js --name test

cd /vagrant/server/applications/proxy/services/web
pm2 start index.js --name proxy

cd /vagrant/server/applications/account/server/services/web
pm2 start index.js --name account

cd /vagrant/server/applications/oauth-access/services/web
pm2 start index.js --name oauth-access
```
