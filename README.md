<h1 align="center">portscan</h1>

<h4 align="center">Scanner de portas TCP simples e rápido, escrito em Python.</h4>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.6%2B-blue" alt="Python 3.6+">
  <img src="https://img.shields.io/badge/depend%C3%AAncias-nenhuma-brightgreen" alt="Sem dependências">
</p>

<p align="center">
  <a href="#recursos">Recursos</a> •
  <a href="#instalação">Instalação</a> •
  <a href="#uso">Uso</a> •
  <a href="#aviso-legal">Aviso legal</a>
</p>

---

O `portscan` verifica quais portas TCP de um host estão abertas, usando apenas a biblioteca padrão do Python.

## Recursos

- Varredura das portas mais comuns por padrão
- Varredura completa (1–65535) com `-f` ou `--full`
- Até 100 conexões em paralelo
- Aceita IP ou nome de host
- Saída em tabela, ordenada por porta

## Instalação

```sh
git clone https://github.com/SEU_USUARIO/portscan.git
cd portscan
```

## Uso

```sh
python3 portscan.py -h
```

```console
Uso: python3 portscan.py <host> [-f]
```

| Opção | Descrição |
|---|---|
| `<host>` | IP ou nome do alvo (deve ser o primeiro argumento) |
| `-f`, `--full` | Testa todas as portas |
| `-h`, `--help` | Mostra a ajuda |

### Exemplos

```sh
python3 portscan.py 127.0.0.1
python3 portscan.py 127.0.0.1 --full
```

Exemplo de saída (ilustrativo):

```console
PORTA          SERVIÇO
22/tcp         ssh
80/tcp         http
```

> O nome do serviço é indicado pelo número da porta. Não há detecção real do serviço.

## Aviso legal

Use somente em sistemas seus ou com autorização explícita. Você é responsável pelo uso que fizer desta ferramenta.
