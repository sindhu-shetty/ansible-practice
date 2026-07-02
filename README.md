## Setup

### Prerequisites
- Ansible installed on control node
- SSH key-based access to managed nodes
- Python 3.7+ on managed nodes

### Run the main playbook
```bash
ansible-playbook -i inventory.ini site.yml
```

### Run with a different package
```bash
ansible-playbook -i inventory.ini playbook.yml -e "package_name=curl"
```

### Run with vault secrets
```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

### Run error handling demo
```bash
ansible-playbook -i inventory.ini error_handling.yml
```

## Key Concepts Demonstrated

**Idempotency** — running the same playbook twice produces the same result.
Second run shows `changed=0` confirming no unnecessary changes were made.

**Handler trigger** — handlers only fire when a notifying task reports `changed`.
Config deployments trigger nginx reload only when the config actually changed.

**Vault encryption** — sensitive data stored encrypted, safe for version control.
Decrypted at runtime only, never exposed in plain text.

**Auto rollback** — block/rescue pattern automatically restores previous state
if a deployment fails, with always block ensuring team notification either way.

## Environment

- Control node: macOS (Apple Silicon M5)
- Managed nodes: Ubuntu 22.04 (Docker containers for local practice)
- Ansible version: 14.0.0
- Python version: 3.10 (on managed nodes)

## Author

Sindhu Shetty — Senior SRE  
[LinkedIn](https://linkedin.com/in/sindhu-shetty-76a035165) | [GitHub](https://github.com/sindhu-shetty)
