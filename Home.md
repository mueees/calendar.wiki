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