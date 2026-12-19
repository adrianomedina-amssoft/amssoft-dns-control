# AMS DNS Control

Gerencie o DNS recursivo do seu provedor com Unbound. Pelo painel, você pode
autorizar redes, configurar bloqueios e acompanhar consultas e desempenho.

## Instalação

Use Debian 12 `amd64` com acesso à internet, partição raiz em `ext4` e
suporte a `fs-verity`. Se faltar o `curl`, execute `sudo apt update && sudo apt install curl`.

Para instalar o DNS Control, execute no Bash com permissão para usar `sudo`.

```bash
(set -o pipefail && curl -fsSL https://github.com/adrianomedina-amssoft/amssoft-dns-control/releases/latest/download/install.sh | sudo bash)
```

[Como verificar a assinatura antes de instalar](SECURITY.md#verificar-o-instalador)

## Primeiro acesso

Abra o endereço exibido no terminal. Se o instalador mostrar a impressão
SHA-256 do certificado, compare-a com a do navegador antes de entrar.
Configure o acesso ao painel e informe sua licença para ativar o DNS.

## Licença e atualizações

A compra quitada garante uso permanente e inclui 12 meses de suporte e
atualizações. A renovação é opcional. Sem renovar, você continua usando a
versão instalada.

Para atualizar, acesse **Configurações → Atualização**.
