# Política de segurança

Relate problemas de segurança pelos canais privados de suporte da AMS SOFT.
Não publique credenciais, licenças, dados de clientes ou registros do servidor
em issues públicas.

## Verificar o instalador

O comando rápido do [README](README.md) executa o script recebido do GitHub.
Para conferir a assinatura do próprio script antes de executá-lo, obtenha
a chave pública `release-public.pem` por um canal autenticado da AMS SOFT.
Salve a chave em um diretório novo, entre nele e execute o bloco completo.

```bash
base="https://github.com/adrianomedina-amssoft/amssoft-dns-control/releases/latest/download"
curl --proto '=https' --proto-redir '=https' -fsSL "$base/install.sh" -o install.sh &&
curl --proto '=https' --proto-redir '=https' -fsSL "$base/install.sh.sig" -o install.sh.sig &&
openssl dgst -sha256 -verify ./release-public.pem -signature install.sh.sig install.sh &&
sudo bash ./install.sh
```

Se a verificação falhar, interrompa a instalação e contate o suporte.
Nos dois procedimentos, o instalador confere a chave pública, as assinaturas
do script de preparação e do manifesto e a integridade do pacote.

## Suporte

Somente a versão estável mais recente recebe manutenção. Ao abrir um chamado,
informe a versão instalada e omita bancos, cookies, tokens, chaves e arquivos
de configuração com dados sensíveis.
