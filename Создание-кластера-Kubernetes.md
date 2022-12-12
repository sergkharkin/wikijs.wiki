
`sudo kubeadm config images pull `

Инициализация кластера на мастер-ноде:

`sudo kubeadm init` (выдаст ссылку для подключения worker-нод)

`mkdir -p $HOME/.kube`

`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config `

`sudo chown $(id -u):$(id -g) $HOME/.kube/config `

Подключение worker-нод (токен выдаст мастер):
`sudo kubeadm join 94.131.97.145:6443 --token ga5ram.s0kjth07lorpsvp9 \
	--discovery-token-ca-cert-hash sha256:153e51b5137a2bbc9e429c802efa3f464d0b213e4f46c1dd51dda99f0e8278f0`

Добавление role для ноды:

sudo kubectl label node worker-node node-role.kubernetes.io/worker=worker

