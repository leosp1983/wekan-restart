# wekan-restart

## Objetivo

Reinicia a aplicação Wekan (quadro Kanban self-hosted, instalado via snap).

## Como funciona

O playbook (`restart_wekan.yml`) para o snap `wekan`, aguarda 10 segundos e o inicia novamente.

## Requisitos

- Acesso SSH ao servidor onde o Wekan está instalado via snap.

## Uso

```bash
ansible-playbook restart_wekan.yml -l nome-do-servidor
```

## Segurança

Nenhuma credencial ou hostname interno neste projeto.
