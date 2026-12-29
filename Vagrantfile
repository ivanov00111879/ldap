Vagrant.configure("2") do |config|
  config.vm.box = "almalinux-9"
  config.vm.box_check_update = false
  config.vm.boot_timeout = 600

  config.vm.provider :virtualbox do |v|
    v.memory = 2048
    v.cpus = 2
    v.customize ["modifyvm", :id, "--nictype1", "82540EM"]
    v.customize ["modifyvm", :id, "--nictype2", "82540EM"]
  end

  # 1. Сначала поднимаем и настраиваем сервер FreeIPA
  config.vm.define "ipa.otus.lan" do |ipa|
    ipa.vm.hostname = "ipa.otus.lan"
    ipa.vm.network "private_network", ip: "192.168.57.10"

    ipa.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/server.yml"
      ansible.config_file = "ansible/ansible.cfg"
    end
  end

  # 2. Затем поднимаем клиентов и подключаем их к готовому серверу
  clients = [
    { :name => "client1.otus.lan", :ip => "192.168.57.11" },
    { :name => "client2.otus.lan", :ip => "192.168.57.12" }
  ]

  clients.each do |opts|
    config.vm.define opts[:name] do |client|
      client.vm.hostname = opts[:name]
      client.vm.network "private_network", ip: opts[:ip]

      client.vm.provision "ansible" do |ansible|
        ansible.playbook = "ansible/client.yml"
        ansible.config_file = "ansible/ansible.cfg"
      end
    end
  end
end
