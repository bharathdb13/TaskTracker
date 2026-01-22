.PHONY: start-task-tracker
SHELL := /bin/bash
start-task-tracker:
	@if [[ "$(MANAGED_K8S_CLUSTER)" != "1" && \
		"$$(find /var/lib/bitnami -maxdepth 0 -printf "%U")" != "1001" ]] ; \
		then echo -e 'set MANAGED_K8S_CLUSTER="1" or \nRUN commands: \n' \
		'sudo mkdir -p /var/lib/bitnami \n' \
		'sudo chown -R 1001:1001 /var/lib/bitnami\n'; \
		exit 1; \
	fi
	kubectl apply -f ./manifest/namespace.yml; \
	kubectl apply -f ./manifest/mongodb-pv-pvc.yml; \
	make deploy-mongodb; \
	kubectl apply -f ./manifest/backend.yml; \
	kubectl apply -f ./manifest/frontend.yml; \
	make deploy-traefik; \
	kubectl apply -f ./manifest/ingress-route.yml

.PHONY: stop-task-tracker
stop-task-tracker:
	kubectl delete -f ./manifest/ingress-route.yml; \
	helm uninstall -n traefik traefik; \
	kubectl delete -f ./manifest/frontend.yml; \
	kubectl delete -f ./manifest/backend.yml; \
	helm uninstall -n task-tracker task-tracker-db; \
	kubectl delete -f ./manifest/mongodb-pv-pvc.yml; \
	kubectl delete -f ./manifest/namespace.yml

.PHONY: port-forward-task-tracker-3000
port-forward-task-tracker-3000:
	kubectl port-forward -n traefik svc/traefik --address 0.0.0.0 3000:80

.PHONY: deploy-traefik
deploy-traefik:
	-helm repo add traefik https://traefik.github.io/charts
	helm install -n traefik --create-namespace traefik traefik/traefik

.PHONY: deploy-mongodb
deploy-mongodb:
	-helm repo add bitnami https://charts.bitnami.com/bitnami
	helm install -n task-tracker task-tracker-db bitnami/mongodb \
		-f ./manifest/mongodb-helm-values.yml

