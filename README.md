ansible-role-quiz-ansible
=========================

Rôle Ansible pour déployer l'application quiz-ansible (une app Node.js/Vite) sur des serveurs Linux.
Compatible Debian/Ubuntu et RedHat/Rocky Linux.

Ce que fait le rôle
-------------------

- Met à jour les paquets
- Installe git et Node.js (via NodeSource)
- Clone le dépôt quiz-ansible
- Fait un `npm install` puis un `npm run build`
- Installe `serve` en global
- Lance l'app en tâche de fond sur le port 3000

Prérequis
---------

- Ansible 2.14 ou plus récent
- Accès root (ou sudo) sur la machine cible
- Accès internet pour récupérer Node.js et cloner le dépôt

Variables
---------

Les valeurs par défaut sont dans `defaults/main.yml` :

| Variable         | Valeur par défaut                                       | Description                              |
|------------------|---------------------------------------------------------|------------------------------------------|
| `quiz_repo`      | https://gitlab.com/ftutorials-labs/quiz-ansible.git     | URL du dépôt à cloner                    |
| `quiz_dest`      | /opt/quiz-ansible                                       | Répertoire de déploiement                |
| `quiz_version`   | main                                                    | Branche / tag Git à utiliser             |
| `quiz_port`      | 3000                                                    | Port d'écoute de l'application           |
| `quiz_log`       | /var/log/quiz-ansible.log                               | Fichier de log                           |
| `nodejs_version` | "23"                                                    | Version majeure de Node.js à installer   |

Exemple de playbook
-------------------

```yaml
---
- name: Déploiement de quiz-ansible
  hosts: all
  become: true
  roles:
    - ansible-role-quiz-ansible
```

Pour changer le port d'écoute :

```yaml
- hosts: all
  become: true
  roles:
    - role: ansible-role-quiz-ansible
      vars:
        quiz_port: 8080
```

Exécution :

```bash
ansible-playbook -i inventaire playbooks/ansible-role-quiz-ansible.yaml
```

Une fois terminé, l'application est accessible sur `http://<ip_du_serveur>:3000`.

Structure
---------

```
ansible-role-quiz-ansible/
├── defaults/main.yml   # variables modifiables
├── handlers/main.yml
├── meta/main.yml       # infos pour Ansible Galaxy
├── tasks/
│   ├── main.yml        # logique principale
│   ├── debian.yml      # install Node.js sur Debian/Ubuntu
│   └── redhat.yml      # install Node.js sur RedHat/Rocky
├── tests/
├── vars/main.yml
└── README.md
```

Licence
-------

MIT

Auteur
------

Rôle réalisé dans le cadre d'un TP Ansible.
