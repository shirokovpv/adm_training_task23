ENV['VAGRANT_SERVER_URL'] = 'https://vagrant.elab.pro'
MACHINES = {
  :server => {
        :box_name => "ubuntu/jammy64",
        :box_version => "1.0.0",
        :vm_name => "server",
        :net => [   
                    #ip, adapter, netmask, virtualbox__intnet
                    ['192.168.56.10', 5, "255.255.255.0"],
                ]
  },

  :client => {
        :box_name => "ubuntu/jammy64",
        :box_version => "1.0.0",
        :vm_name => "client",
        :net => [   
                    #ip, adapter, netmask, virtualbox__intnet
                    ['192.168.56.20', 5, "255.255.255.0"],
                ]
  },

}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|
    
    config.vm.define boxname do |box|
    config.vm.boot_timeout = 600
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]

      if boxconfig[:vm_name] == "client"
       box.vm.provision "ansible" do |ansible|
        ansible.playbook = "provision.yaml"
        ansible.inventory_path = "hosts"
        ansible.host_key_checking = "false"
        ansible.limit = "all"
       end
      end

      boxconfig[:net].each do |ipconf|
        box.vm.network("private_network", ip: ipconf[0], adapter: ipconf[1], netmask: ipconf[2], virtualbox__intnet: ipconf[3])
      end
     end
  end
end
