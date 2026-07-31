# -*- mode: ruby -*-
# vi: set ft=ruby :


NODES = {
  "node1" => { ip: "192.168.56.10", cpus: 2, memory: 1536},
  "node2"  => { ip: "192.168.56.11", cpus: 1, memory: 1536},
  "node3"  => { ip: "192.168.56.12", cpus: 1, memory: 1536},
}



Vagrant.configure("2") do |config|

  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_version = "202510.26.0"
  config.vm.box_check_update = false

  NODES.each do |name, body|
    config.vm.define name do |node|
    node.vm.hostname = name
    node.vm.network "private_network", ip: body[:ip]
    
    node.vm.provider "virtualbox" do |vb|
        vb.name   = name
        vb.cpus   = body[:cpus]
        vb.memory = body[:memory]
        vb.gui    = false
      end
    node.vm.boot_timeout = 600

	if name == NODES.keys.last #esto es para poder aprovisionar TODOS los nodos al final
        node.vm.provision "ansible" do |ansible|
          ansible.limit = "all" #dice que el playbook que vine lo van a tener que aplicar todos
          ansible.playbook = "playbooks/site.yml"
          ansible.groups = {
            "master" => ["node1"],
            "workers" => ["node2", "node3"]
          }
          ansible.host_vars = {#esto settea el inventory
            "node1" => { "ansible_host" => "192.168.56.10" },
            "node2" => { "ansible_host" => "192.168.56.11" },
            "node3" => { "ansible_host" => "192.168.56.12" },
          }
        end
    
      end
    end 
  end
end
