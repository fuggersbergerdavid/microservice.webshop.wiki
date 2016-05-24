Welcome to the microservice.webshop wiki!
# What was done:
- created empty project microservice.webshop
- created the nodejs.express projects
- added all projects to their own local git repo
- (set up Kafka http://kafka.apache.org/documentation.html#quickstart)
- created nodejs.express frontend-service and added to own local git repo
- set up ZeroMQ:
 1. set up zeromq (no broker) http://zeromq.org/intro:get-the-software (install _pkg-config_ (already installed), _libtool_ 2.4.2-1, build-essential (already installed), autoconf 2.6.9-6, automake (already installed), uuid-dev 2.20.1-5).
 2. Handle ./configure fails bc Crypt libsodium (https://github.com/zeromq/libzmq/issues/1556).
 3. Rerun ldconfig with "sudo ldconfig" so that libs can be loaded.
 4. Install node module npm install zmq for services that need it and add to package.json
- set up Consul http://www.consul.io/intro/getting-started/install.html
 - (consul agent -server -bootstrap-expect 1 -data-dir /tmp/consul was edited in tutorial to -dev on 27.12. see github update from 0.6.0 to 0.6.1!!)
 - download 0.6.1 zip and extract
 - sudo cp consul /bin
 - consul agent -dev (ec: check with consul members; consistent: use http API or DNS interface )
 - create config folder: sudo mkdir /etc/consul.d
 - follow tutorial and create config for service 
 - ... consul agent -dev -config-dir /etc/consul.d -ui -advertise=52.200.204.48
- set up Kubernetes http://kubernetes.io/v1.1/docs/getting-started-guides/vagrant.html:
 - set up vagrant 1.8.1 (.deb)
 - set up virtualbox 4.3.28 (.deb)
    * download and install .deb
    * sudo adduser $USER vboxusers (https://wiki.ubuntuusers.de/VirtualBox/Installation/#Nacharbeit-Benutzer-der-Gruppe-hinzufuegen)
    * newgrp - vboxusers
    * go to bios settings (enter -> bios), security->virtualisation: make sure vt-x and vt-d (?) are enabled!
 - follow tutorial
  - export KUBERNETES_PROVIDER=vagrant (permanently do this in .bashrc or .profile otherwise only session); (set ENV['NUM_MINIONS']. It defaults to 1); export KUBERNETES_MINION_MEMORY=2048 , export KUBERNETES_MASTER_MEMORY=1536 or export KUBERNETES_MEMORY=2048;  export NUM_MINIONS=2
  - curl -sS https://get.k8s.io | bash (in directory you want kubernetes) || ./cluster/kube-up.sh
  - test and list minion nodes with: ./cluster/kubectl.sh get nodes
  - view withkubernetes ui or cockpit
  - list pods: ./cluster/kubectl.sh get pods; list services: ./cluster/kubectl.sh get services; list replication manager: ./cluster/kubectl.sh get replicationcontrollers
  - dont use "vagrant halt" to stop cluster! always use ./cluster/kube-down.sh (for clean state vagrant destroy -> vagrant box remove)! Fix this in docu
  - DEBUG: to see what has happened/debug ./cluster/kubectl.sh get events, ./cluster/validate-cluster.sh 
   - login nodes and view logs: vagrant ssh minion-1 , check logs sudo cat /var/log/salt/minion
   , sudo journalctl -r -u kubelet , sudo journalctl -l -u kube-apiserver, systemctl status, systemctl --failed, for SERVICES in flanneld docker kube-proxy.service kubelet.service; \
do echo --- $SERVICES --- ; systemctl is-active $SERVICES ; \
systemctl is-enabled $SERVICES ; echo "";  done
   - see newest issues https://github.com/kubernetes/kubernetes/issues?page=1&q=is%3Aissue+is%3Aopen, 
http://stackoverflow.com/questions/tagged/kubernetes
   - debug tips: https://access.redhat.com/documentation/en/red-hat-enterprise-linux-atomic-host/7/getting-started-with-containers/chapter-4-troubleshooting-kubernetes
- set up Docker 1.9.1-0~trusty (https://docs.docker.com/engine/installation/ubuntulinux/)
- dockerize services (https://docs.docker.com/engine/examples/nodejs_web_app/)
 - all in repo: touch Dockerfile
 - nano Dockerfile and follow tutorial + install zeromq https://github.com/JustinTulloss/zeromq.node/issues/225 (./configure --without-libsodium) , https://hub.docker.com/r/zapier/nodejs/~/dockerfile/ (dont use his repo just die idea), npm issue http://stackoverflow.com/questions/21168141/cannot-install-packages-using-node-package-manager-in-ubuntu (dont use legacy instead use link https://gist.github.com/thom-nic/724a2af410e90a654e35), zmq needs nodejs 4.2.4 use n (http://stackoverflow.com/questions/7718313/how-to-change-to-an-older-version-of-node-js)!!
 - sudo docker build -t frontend-service-centos .
 - sudo docker images
 - sudo docker run -p 49160:3000 -d frontend-service-centos
 - sudo docker ps
 - sudo docker logs 09663fbf67bf
 - curl -i localhost:49160
 - [ sudo docker commit 09663fbf67bf frontend-service-centos (http://www.jamescoyle.net/how-to/1512-export-and-import-a-docker-image-between-nodes)
 - sudo docker save frontend-service-centos > /tmp/frontend-service-centos.tar
 - sudo docker load -i /tmp/frontend-service-centos.tar (http://stackoverflow.com/questions/30400793/deploying-local-docker-image-dockerfile-as-local-kubernetes-pod) ]
 - sudo docker tag 06669ff7db5c fdavid/frontend-service-centos:latest
 - sudo docker login (register https://hub.docker.com/)
 - sudo docker push fdavid/frontend-service-centos
- deploy on kubernetes
 - make frontend-service- pod / service / rc .yaml
 - ./cluster/kubectl.sh create -f ./frontend-service-service.yaml
 - ./cluster/kubectl.sh create -f ./frontend-service-pod.yaml
 - ./cluster/kubectl.sh create -f ./frontend-service-rc.yaml
  - [ ./cluster/kubectl.sh expose pod frontend-service-pod --port=4444 --target-port=3000 --name=frontend --external-ip=10.245.1.3 (minion ip) ]
 - ./cluster/kubectl.sh expose service frontend-service --port=3000 --target-port=3000 --name=frontend-expose --external-ip=10.245.1.3
 - ./cluster/kubectl.sh expose service product-service --port=3001 --target-port=3001 --name=product-expose --external-ip=10.245.1.3
 - ./cluster/kubectl.sh expose service account-service --port=3002 --target-port=3002 --name=account-expose --external-ip=10.245.1.3
 - ./cluster/kubectl.sh expose service order-service --port=3003 --target-port=3003 --name=order-expose --external-ip=10.245.1.3
 - ./cluster/kubectl.sh expose service shoppingcart-service --port=3004 --target-port=3004 --name=shoppingcart-expose --external-ip=10.245.1.3
 - ./cluster/kubectl.sh expose service monolith-service --port=3005 --target-port=3000 --name=monolith-expose --external-ip=10.245.1.3
 - ./cluster/kubectl.sh describe pods
 - ./cluster/kubectl.sh describe services (see if ips match)
- [dockerize Mysql databases 
 - create db folders (db-account-service ...)
 - all in repo: touch Dockerfile
 - nano Dockerfile add 5.6 Dockerfile + entrypoint.sh https://hub.docker.com/_/mysql/ and add mysql statements
 - sudo docker build -t fdavid/db-account-service:latest .
 - sudo docker images ]
- make db- pod / service .yaml with persitent volume
 - make .yamls https://cloud.google.com/container-engine/docs/tutorials/persistent-disk/ for db
 - make .yamls for volume and claim http://kubernetes.io/v1.1/docs/user-guide/persistent-volumes.html
 - install nsf-utils on minion: vagrant ssh minion-1 -> sudo yum install nfs-utils nfs-utils-lib -> sudo systemctl restart nfs(https://github.com/kubernetes/kubernetes/issues/15668 , https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-centos-6)
 - create pv: ./cluster/kubectl.sh create -f ./persistent-volume-create.yaml
 - create claim: ./cluster/kubectl.sh create -f ./persistent-volume-claim.yaml
 - create service
 - create pod 
 - vagrant ssh minion-1 -> sudo docker ps -> sudo docker logs d1603b116ba4 -> sudo docker exec -it d1603b116ba4 bash -> mysql -ppw -> create db...
- setup ELK (https://github.com/pires/kubernetes-elk-cluster)
 - first do E https://github.com/pires/kubernetes-elasticsearch-cluster
  - ./cluster/kubectl.sh create -f service-account.yaml
  - ./cluster/kubectl.sh create -f es-discovery-svc.yaml
  - ./cluster/kubectl.sh create -f es-svc.yaml
  - ./cluster/kubectl.sh create -f es-master-rc.yaml (wait)
  - ./cluster/kubectl.sh create -f es-client-rc.yaml (wait)
  - ./cluster/kubectl.sh create -f es-data-rc.yaml (wait)
 - then LK
  - ./cluster/kubectl.sh create -f service-account-elk.yaml
  - ./cluster/kubectl.sh create -f logstash-service-service.yaml
  - ./cluster/kubectl.sh create -f logstash-service-pod.yaml
  - ./cluster/kubectl.sh create -f kibana-service.yaml
  - ./cluster/kubectl.sh create -f kibana-pod.yaml
 - some changes have to be made: ports, make pod instead replication controller, change some images bc old version etc
 - kibana custom build bc vanilla alpina no dns support and kibana 4.3.0 changes in variable name; dont use ENTRYPOINT in dockerfile it is reserved for parent script!; chmod 777 /run.sh; change pod to allwayspull;
 - ./cluster/kubectl.sh expose service kibana --port=5601 --target-port=5601 --name=kibana-expose --external-ip=10.245.1.4
 - ./cluster/kubectl.sh expose service elasticsearch --port=9200 --target-port=9200 --name=elasticsearch-expose --external-ip=10.245.1.4
- setup logstash-forwarder (https://github.com/pires/docker-logstash-forwarder)
 - modify ms Dockerfiles (needs runit, musl, config, certs, binaries etc)
 - logstash forwarder needs .cert generated with name of logstash-service; logstash needs .cert and .key 
https://github.com/elastic/logstash-forwarder#important-tlsssl-certificate-notes
 - make cert & key: openssl req -x509  -batch -nodes -newkey rsa:2048 -keyout lumberjack.key -out lumberjack.crt -subj /CN=logstash
 - edit: dont use logstash-forwarder bc certificate hell. Use successor filebeat!!
 - CMD in dockerfile only one arg -> RUN in dev? better supervisor that spawns deamons http://blog.trifork.com/2014/03/11/using-supervisor-with-docker-to-manage-processes-supporting-image-inheritance/
 - redirect logs in supervisor so that they are pushed to logstash-master
- setup Prometheus + Grafana (https://github.com/kubernetes/contrib/tree/master/prometheus bzw https://hub.docker.com/r/fabric8/prometheus-kubernetes/tags/)
 - [./cluster/kubectl.sh create -f contrib/prometheus/prometheus-all.json
 - ./cluster/kubectl.sh create -f ./prometheus-service.json ]
 - create own prometheus config and .alerts, disable tls otherwise certificate error
 - ./cluster/kubectl.sh create -f prometheus-service-service.yaml
 - ./cluster/kubectl.sh create -f prometheus-service-pod.yaml
 - ./cluster/kubectl.sh create -f grafana-service-service.yaml
 - ./cluster/kubectl.sh create -f grafana-service-pod.yaml
 - ./cluster/kubectl.sh expose service prometheus --port=9090 --target-port=9090 --name=prometheus-expose --external-ip=10.245.1.3
 - ./cluster/kubectl.sh expose service grafana --port=9999 --target-port=3000 --name=grafana-expose --external-ip=10.245.1.3
- setup prometheus client to expose metrics from microservices
 - npm install in node_modules from services (https://www.npmjs.com/package/prometheus-client)
 - setup client on port 9090; set metric name with namespace metric and label; make route for get /metric
 - export port 9090 in dockerfile
 - in kubernetes allow services to be scraped with setting annotations in service.yamls (http://fabric8.io/guide/annotations.html#management-annotations); set scrape port 9090 in service.yamls
- performance test with 
  - pylot (http://www.pylot.org/gettingstarted.html)
  - siege (https://www.joedog.org/siege-home/)
  - jmeter (http://jmeter.apache.org/)
- e2e test with
  - CasperJS (http://casperjs.org/)
  - casperjs test e2e-test.js
- document with
  - swagger (http://swagger.io/)
  - http-server swagger-editor



# Ideas

- how to handle failure of service if no response? Send email?
- fail fast; inform user
- if user is deleted but other deletes fail no real business implication since user can not log in anymore
 -> only deprecated data in databases that can be cleaned up later? However buying more items than in stock has implications! Also user not happy when orders are canceled after some time... But each case can be handeled differently!
- consistency: unwahrscheinlich das alle instanzen down sind eines services; consistency sollte extern gehandelt werden (parse aggregate log, make consistency service listening to all events and checking, make consistency service using aggregate log); consistency sollte nicht entscheidungen bezüglich implementierung design der ms beeinflussen (z.b. zeromq schnellste queue aber nicht verwenden da kein guarantees) -> eventually consistent. (echte consistenz in rl eh nicht vorhanden).
- session: schwierig between ms. Aber auch mit monolith schwer wenn mehrere instanzen des services und user auf einen neuen kommt mid session...
- Consul agent register on startup https://www.npmjs.com/package/consul
- small teams + ownership motivate (http://gingearstudio.com/why-i-quit-my-dream-job-at-ubisoft)

# Differences
- latency++
- SPA nice to seperate layers for frontend development/design
- data/stream sockets and ipc sockets
- no rollbacks/guarantees that events get delivered if service unavailable...
- server session (only id in cookie) vs cookie session (also session data in cookie)
- server knows all vs client knows all

# TIL

- use jsonp as datatype in ajax call to allow cross domain calls or set Access-Control-Allow-Origin header true (only mozilla?). This only works for GET for POST use json and in nodejs set access-header to "localhost:3000" and Allow-Credentials=true and in ajax call set xhrFields = {withCredentials: true}; so cookies can be transfered!
- Zeromq = zero bus; eig nur eine lib damit viel mehr lightweight