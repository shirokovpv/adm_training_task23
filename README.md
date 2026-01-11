# adm_training_task23
<h1 align="center">Занятие 23. VPN</h1>
<h3 class="western"><span style="font-family: Roboto, serif;"><span style="font-size: small;">Описание задания</span></span></h3>
<ol>
<li style="font-weight: 400;"><span style="font-weight: 400;">Настроить VPN между двумя ВМ в tun/tap режимах, замерить скорость в туннелях, сделать вывод об отличающихся показателях</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Поднять RAS на базе OpenVPN с клиентскими сертификатами, подключиться с локальной машины на ВМ</span></li>
</ol>
<h3 class="western"><a name="_heading=h.df570rpzx1qg"></a><span style="font-family: Roboto, serif;"><span style="font-size: small;">Используемые ОС</span></span></h3>
<p style="line-height: 108%; margin-bottom: 0.28cm;" align="justify"><span style="font-family: Roboto, serif;">Хостовая ОС Ubuntu 24.04 Desktop с установленным Vagrant 2.3.5. VirtualBox версия 7.0.26 r168464</span></span></p>
<h3 class="western"><span style="font-family: Roboto, serif;"><span style="font-size: small;">Выполнение</span></span></h3>
<p>******************************</p>
<p>Ввиду невозможности в нынешних реалиях воспользоваться стандартными репозиториями Vagrant (в РФ они сейчас не доступны), предложено обходное решение. Использован репозиторий, развернутый на&nbsp;<a href="https://vagrant.elab.pro/" rel="nofollow">https://vagrant.elab.pro/</a></p>
<p>Так как официальный пакет последней версии Vagrant также не доступен для скачивания, пакет взят оттуда же. Версия 2.3.5.</p>
<img width="411" height="88" alt="image" src="https://github.com/user-attachments/assets/7591c684-f543-4bf6-bfa8-3706a7648c97" />
<p>&nbsp;</p>
<p>Для подключения репозитория надо добавить в Vagrant-файл строку:</p>
<p><code>ENV['VAGRANT_SERVER_URL'] = 'https://vagrant.elab.pro'</code></p>
<p>И изменить box_name и box_version (как в репозитории, если туда зайти).</p>
<img width="613" height="401" alt="image" src="https://github.com/user-attachments/assets/d0e4e6b4-d4fa-4dd4-a7fd-dd4efddc78b9" />
<p>******************************</p>
<p>Создадим каталог <strong>~/task23,</strong> а в нем Vagrantfile для развертывания виртуальных машин. В файле описаны две ВМ (<strong>server</strong> IP 192.168.56.10 и <strong>client</strong> IP 192.168.56.20) на Ubuntu 22.04. Файл прикладываю сюда.</p>
<img width="1028" height="913" alt="image" src="https://github.com/user-attachments/assets/be13286e-4fd1-4d2d-841a-bb3d8258fc96" />
<p>&nbsp;</p>
<p><span style="font-weight: 400;">В Vagrantfile есть блок Ansible, запускающий плейбук provision.yaml, который мы создадим в этом же каталоге. Все основные действия по настройке будут производиться плейбуком.</span></p>
<p><span style="font-weight: 400;">Файл инвентаризации hosts (создаем в этом же каталоге) хранит информацию для Ansible о том, как подключиться к хостам. Содержимое файла:</span></p>
<pre>[clients]
server ansible_host=192.168.56.10 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/server/virtualbox/private_key
client ansible_host=192.168.56.20 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/client/virtualbox/private_key
</pre>
<p><span style="font-weight: 400;">Также по ходу задания понадобятся вспомогательные файлы. Все файлы и плейбук прикладываю сюда.</span></p>
<p>&nbsp;</p>
<p><strong>1. TUN/TAP режимы VPN (настройка с помощью Ansible)</strong></p>
<p><em>1) Устанавливаем нужные пакеты с помощью этого блока:</em></p>
<pre>- name: Install packages # Ставим пакеты
  hosts: all
  become: true
  tasks:
    - name: Ensure openvpn package is installed # Ставим openvpn
      ansible.builtin.apt:
        name: openvpn
        state: present
        update_cache: yes
    - name: Ensure iperf3 package is installed # Ставим iperf3
      ansible.builtin.apt:
        name: iperf3
        state: present
        update_cache: yes
</pre>
<p><em>2) Настраиваем хост server:</em></p>
<p>Создадим два файла: конфигурационный файл OpenVPN server.conf и файл-юнит openvpn.service</p>
<p>Содержимое файла server.conf:</p>
<img width="460" height="240" alt="image" src="https://github.com/user-attachments/assets/00c96bde-d8ff-442a-b1d1-2c92cb25da66" />
<p>&nbsp;</p>
<p>Содержимое файла openvpn.service:</p>
<img width="654" height="260" alt="image" src="https://github.com/user-attachments/assets/dbc20b0f-621f-4bd1-8a71-7319333de059" />
<p>&nbsp;</p>
<pre>- name: Setup server # Настраиваем сервер
  hosts: server
  become: true
  tasks:
    - name: Generate key # Создаем ключ
      ansible.builtin.shell: openvpn --genkey secret /etc/openvpn/static.key
    - name: Configure openvpn with a custom config file # Заполняем конфиг из шаблона (шаблон в этом же каталоге с плейбуком)
      ansible.builtin.template:
        src: server.conf
        dest: /etc/openvpn/server.conf 
        owner: root
        group: root
        mode: '0644'
    - name: Create service unit # Создаем сервис из шаблона (шаблон в этом же каталоге с плейбуком)
      ansible.builtin.template:
        src: openvpn.service
        dest: /etc/systemd/system/openvpn@.service 
        owner: root
        group: root
        mode: '0644'
    - name: Make sure a service unit is running # Запускаем сервис
      ansible.builtin.systemd_service:
        state: started
        name: openvpn@server
    - name: Make sure a service unit is enabled # Включаем сервис
      ansible.builtin.systemd_service:
        name: openvpn@server
        enabled: true
</pre>
<p><em>3) Копируем сгенерированный на сервере ключ на клиент:</em></p>
<pre>- name: Fetch file from source host to control node # Копируем ключ с сервера во временный каталог
  hosts: server
  become: true
  tasks:
    - name: Fetch the file
      ansible.builtin.fetch:
        src: /etc/openvpn/static.key
        dest: /tmp/
        flat: yes
- name: Push file from control node to destination host # Копируем ключ на клиент
  hosts: client
  become: true
  tasks:
    - name: Copy the fetched file to the destination
      ansible.builtin.copy:
        src: /tmp/static.key 
        dest: /etc/openvpn/
        owner: root
        group: root
        mode: '0644'
</pre>
<p>Используем <strong>flat: yes</strong>, потому что fetch создает кучу подкаталогов в месте назначения (в зависимости от того, где лежал копируемый файл), а нам этого не надо.</p>
<p><em>4) Настраиваем хост client:</em></p>
<p>Понадобится конфигурационный файл OpenVPN client.conf и ранее созданный файл-юнит openvpn.service</p>
<p>Содержимое файла client.conf:</p>
<img width="654" height="279" alt="image" src="https://github.com/user-attachments/assets/3c63bbe3-1cc8-438f-b622-095a62931c7a" />
<p>&nbsp;</p>
<pre>- name: Setup client  # Настраиваем клиент
  hosts: client
  become: true
  tasks:
    - name: Configure openvpn with a custom config file # Заполняем конфиг из шаблона (шаблон в этом же каталоге с плейбуком)
      ansible.builtin.template:
        src: client.conf
        dest: /etc/openvpn/server.conf 
        owner: root
        group: root
        mode: '0644'
    - name: Create service unit # Создаем сервис из шаблона (шаблон в этом же каталоге с плейбуком)
      ansible.builtin.template:
        src: openvpn.service
        dest: /etc/systemd/system/openvpn@.service 
        owner: root
        group: root
        mode: '0644'
    - name: Make sure a service unit is running # Запускаем сервис
      ansible.builtin.systemd_service:
        state: started
        name: openvpn@server
    - name: Make sure a service unit is enabled # Включаем сервис
      ansible.builtin.systemd_service:
        name: openvpn@server
        enabled: true
</pre>
<p>Плейбук готов, файлы готовы, можно запускать <code>vagrant up</code>. Запускаем, ждем.</p>
<img width="1099" height="349" alt="image" src="https://github.com/user-attachments/assets/618c6ef6-eeda-4b9b-90e6-488011789328" />
<p>&nbsp;</p>
<p><strong>Далее необходимо замерить скорость в туннеле (уже на хостах):</strong><span style="font-weight: 400;">&nbsp;</span></p>
<ol>
<li style="font-weight: 400;"><span style="font-weight: 400;">На хосте server запускаем iperf3 в режиме сервера: <code>iperf3 -s &</code></span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">На хосте client запускаем iperf3 в режиме клиента и замеряем скорость в туннеле: <code>iperf3 -c 10.10.10.1 -t 40 -i 5</code></span></li>
</ol>
<img width="1635" height="576" alt="image" src="https://github.com/user-attachments/assets/380623f6-854a-4e8a-9920-cff7f514cbca" />
<p>&nbsp;</p>
<p><span style="font-weight: 400;">Повторяем пункты 1-2 для режима работы tun. </span><span style="font-weight: 400;"><br /></span><span style="font-weight: 400;">Меняем конфигурационные файлы сервера и клиента (изменяем только tap на tun в директиве dev), перезагружаем сервис и снова запускаем iperf3.</span></p>
<img width="1635" height="576" alt="image" src="https://github.com/user-attachments/assets/418b966e-071f-427a-81bb-0f9eef0aab46" />
<img width="1635" height="576" alt="image" src="https://github.com/user-attachments/assets/5aa1806a-2237-465c-8bf5-7f536eaf708d" />
<p>&nbsp;</p>
<div class="Fv6NCb" data-sfc-cp="" data-ved="2ahUKEwj766q1lIOSAxV90PACHWg9EpQQ-q4QegQIBxAA" data-processed="true">
<table class="NRefec" data-animation-nesting="" data-processed="true">
<tbody data-processed="true">
<tr class="cZCYO" data-sfc-cp="" data-processed="true">
<th class="iry6k" colspan="undefined" data-sfc-cp="" data-processed="true">Характеристика<button class="rBl3me" tabindex="0" data-amic="true" data-icl-uuid="4cc858ad-a010-49a3-abb7-865c133228f3" data-wiz-attrbind="disabled=iKTGo_2a/C5gNJc;class=iKTGo_2a/UpSNec" data-ved="2ahUKEwj766q1lIOSAxV90PACHWg9EpQQye0OegQIBxAB" data-processed="true"></button></th>
<th class="iry6k" colspan="undefined" data-sfc-cp="" data-processed="true">TUN</th>
<th class="iry6k" colspan="undefined" data-sfc-cp="" data-processed="true">TAP</th>
</tr>
<tr class="cZCYO" data-sfc-cp="" data-processed="true">
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true"><strong class="Yjhzub" data-processed="true">Уровень OSI</strong></td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Сетевой (уровень 3)</td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Канальный (уровень 2)</td>
</tr>
<tr class="cZCYO" data-sfc-cp="" data-processed="true">
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true"><strong class="Yjhzub" data-processed="true">Работает с</strong></td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">IP-пакетами</td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Кадрами Ethernet</td>
</tr>
<tr class="cZCYO" data-sfc-cp="" data-processed="true">
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true"><strong class="Yjhzub" data-processed="true">Назначение</strong></td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Маршрутизация, виртуальные IP-сети</td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Мостовые соединения (Bridge), LAN-эмуляция</td>
</tr>
<tr class="cZCYO" data-sfc-cp="" data-processed="true">
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true"><strong class="Yjhzub" data-processed="true">Трафик</strong></td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Только IP</td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">IP и не-IP (ARP, IPX, MAC)</td>
</tr>
<tr class="cZCYO" data-sfc-cp="" data-processed="true">
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true"><strong class="Yjhzub" data-processed="true">Адресация</strong></td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Использует IP-адреса</td>
<td class="cOeeGf" colspan="undefined" data-sfc-cp="" data-processed="true">Использует MAC-адреса</td>
</tr>
</tbody>
</table>
</div>
<div class="Y3BBE" data-sfc-cp="" data-hveid="CAgQAA" data-processed="true">Выбор зависит от задачи: TUN для маршрутизации IP-трафика, TAP &mdash; для создания прозрачной локальной сети с полным Ethernet-функционалом.<span class="uJ19be notranslate" data-wiz-uids="iKTGo_37,iKTGo_38" data-processed="true"><span class="vKEkVd" data-animation-atomic="" data-wiz-attrbind="class=iKTGo_36/TKHnVd" data-processed="true">&nbsp;</span></span></div>
<p>&nbsp;</p>
<p><strong>2. RAS на базе OpenVPN</strong></p>
<p><em>1) Настройка сервера:</em><span style="font-weight: 400;">&nbsp;</span></p>
<p><span style="font-weight: 400;">#Останавливаем сервис</span></p>
<p><span style="font-weight: 400;"><code>systemctl stop openvpn@server</code></span></p>
<p># Устанавливаем необходимые пакеты</p>
<p><code><span style="font-weight: 400;">apt install easy-rsa</span></code></p>
<p># Инициализируем PKI</p>
<p><code>cd /usr/share/easy-rsa</code></p>
<p><code>./easyrsa init-pki</code></p>
<p><code>./easyrsa build-ca</code></p>
<p># Генерируем необходимые ключи и сертификаты для сервера&nbsp;</p>
<p><code><span style="font-weight: 400;">echo 'rasvpn' | /usr/share/easy-rsa/easyrsa gen-req server nopass</span></code></p>
<p><code><span style="font-weight: 400;">echo 'yes' | /usr/share/easy-rsa/easyrsa sign-req server server&nbsp;</span></code></p>
<p><code><span style="font-weight: 400;">/usr/share/easy-rsa/easyrsa gen-dh</span></code></p>
<p><code><span style="font-weight: 400;">openvpn --genkey secret ca.key</span></code></p>
<p># Генерируем необходимые ключи и сертификаты для клиента</p>
<p><code><span style="font-weight: 400;">echo 'client' | /usr/share/easy-rsa/easyrsa gen-req client nopass</span></code></p>
<p><code><span style="font-weight: 400;">echo 'yes' | /usr/share/easy-rsa/easyrsa sign-req client client</span></code></p>
<p># Изменяем конфигурационный файл сервера</p>
<p><code>nano /etc/openvpn/server.conf</code></p>
<p># Содержимое файла server.conf</p>
<pre>port 1207 
proto udp 
dev tun 
ca /usr/share/easy-rsa/pki/ca.crt 
cert /usr/share/easy-rsa/pki/issued/server.crt 
key /usr/share/easy-rsa/pki/private/server.key 
dh /usr/share/easy-rsa/pki/dh.pem 
server 10.10.10.0 255.255.255.0 
ifconfig-pool-persist ipp.txt 
client-to-client 
client-config-dir /etc/openvpn/client 
keepalive 10 120 
comp-lzo 
persist-key 
persist-tun 
status /var/log/openvpn-status.log 
log /var/log/openvpn.log 
verb 3
</pre>
<img width="650" height="448" alt="image" src="https://github.com/user-attachments/assets/969eaf6a-8bca-4ed7-9995-f04a196f2359" />
<p>&nbsp;</p>
<p># Зададим параметр iroute для клиента</p>
<p><code>echo 'iroute 10.10.10.0 255.255.255.0' &gt; /etc/openvpn/client/client</code></p>
<p># Запускаем сервис</p>
<p><code><span style="font-weight: 400;">systemctl start openvpn@server</span></code></p>
<p><span style="font-weight: 400;"><em>2) На клиенте:</em></span></p>
<p><span style="font-weight: 400;"># Необходимо создать файл client.conf со следующим содержимым:</span></p>
<pre>dev tun 
proto udp 
remote 192.168.56.10 1207 
client 
resolv-retry infinite 
remote-cert-tls server 
ca ./ca.crt 
cert ./client.crt 
key ./client.key 
route 192.168.56.0 255.255.255.0 
persist-key 
persist-tun 
comp-lzo 
verb 3
</pre>
<p><span style="font-weight: 400;"># Скопировать в одну директорию с client.conf файлы с сервера:</span></p>
<p><span style="font-weight: 400;">/usr/share/easy-rsa/pki/ca.crt&nbsp;</span></p>
<p><span style="font-weight: 400;">/usr/share/easy-rsa/pki/issued/client.crt&nbsp;</span></p>
<p><span style="font-weight: 400;">/usr/share/easy-rsa/pki/private/client.key</span></p>
<p>***</p>
<p>Для этого можно использовать плагин vagrant-scp. Поскольку официальный репозиторий Vagrant не доступен, можно установить его так: <code>vagrant plugin install --plugin-clean-sources --plugin-source https://rubygems.org vagrant-scp</code></p>
<p>При копировании используется пользователь vagrant, поэтому файлы надо сначала скопировать в /home/vagrant (иначе доступ не получим). Возможно, придется еще сменить владельца файлов на vagrant</p>
<p>Команды будут выглядеть так:</p>
<p>- с сервера к себе</p>
<p>shirokovpv@SPB300:~/task23$ <code>vagrant scp server:/home/vagrant/ca.crt ./</code></p>
<p>- от себя на клиент</p>
<p>shirokovpv@SPB300:~/task23$ <code>vagrant scp ./ca.crt client:/home/vagrant</code></p>
<p>***</p>
<p><span style="font-weight: 400;">Далее можно проверить подключение с помощью: <code>openvpn --config client.conf --daemon</code></span></p>
<p><span style="font-weight: 400;"><code>--daemon</code> позволяет подключаться в фоновом режиме, чтобы не запускать другой терминал.</span></p>
<img width="808" height="123" alt="image" src="https://github.com/user-attachments/assets/dfc70c99-e15b-42e9-85a2-1d6112312897" />
<p>&nbsp;</p>
<p><span style="font-weight: 400;">Соединение установлено. Проверяем командой <code>netstat -rn</code>, что сеть туннеля импортирована в таблицу маршрутизации. </span></p>
<img width="808" height="324" alt="image" src="https://github.com/user-attachments/assets/d0e2b75c-6478-4dd1-9cec-b63d08e2397b" />
<p><span style="font-weight: 400;">Задание завершено.</span></p>











