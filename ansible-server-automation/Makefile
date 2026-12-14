.PHONY: ping syntax lint deploy verify idempotency
ping:
	ansible all -m ping
syntax:
	ansible-playbook site.yml --syntax-check
lint:
	ansible-lint site.yml
deploy:
	ansible-playbook site.yml
verify:
	ansible-playbook verify.yml
idempotency:
	@ansible-playbook site.yml | tee /tmp/second-run.txt | tail -n 8
