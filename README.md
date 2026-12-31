<div align="center">

# 🔍 ScanPort

**Descubra portas TCP abertas em um host, direto pelo terminal.**

![Python](https://img.shields.io/badge/Python-3.6%2B-blue?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/interface-CLI-black)

[Instalação](#-instalação) • [Uso](#-uso) • [Como funciona](#-como-funciona) • [Roadmap](#-roadmap)

</div>

> [!WARNING]
> Use apenas em máquinas suas ou com autorização explícita para testar.

## ✨ Funcionalidades

- 🎯 Varredura das portas mais comuns
- 🌐 Varredura completa (1–65535)
- ⚡ Até 100 conexões em paralelo
- 🏷️ Nome provável do serviço de cada porta
- 🪶 Sem dependências externas

## 📦 Instalação

```bash
git clone https://github.com/SEU_USUARIO/scanport.git
cd scanport
```

## 🚀 Uso

```bash
python3 portscan.py HOST [-f]
```

| Cenário | Comando | Portas |
|---|---|---|
| Rápido (padrão) | `python3 portscan.py 127.0.0.1` | as mais comuns |
| Completo | `python3 portscan.py 127.0.0.1 -f` | 65.535 |
| Ajuda | `python3 portscan.py -h` | nenhuma |

Exemplo de execução (valores ilustrativos):

```text
PORTA          SERVIÇO
22/tcp         ssh
80/tcp         http
```

## ⚙️ Como funciona

1. Converte o nome do host em um endereço IPv4.
2. Tenta abrir uma conexão TCP em cada porta, com limite de 0,5 s.
3. Considera aberta a porta que aceita a conexão.
4. Mostra o serviço associado ao número da porta.

## ⚠️ Limitações

- Apenas TCP e IPv4.
- O serviço não é detectado de verdade, só deduzido pelo número da porta.
- Em redes lentas ou com firewall, portas abertas podem não aparecer.

## 🗺 Roadmap

- [ ] Opções de linha de comando com `argparse`
- [ ] Exportação em JSON
- [ ] Identificação do serviço pelo banner
- [ ] Suporte a IPv6

## 🤝 Contribuindo

Sugestões e correções são bem-vindas. Abra uma *issue* descrevendo a ideia ou o problema, ou envie um *pull request*.

## 👨‍💻 Autor

Desenvolvido por **SEU_NOME**.
