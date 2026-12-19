# AMS DNS Control

Painel para administrar DNS recursivo com Unbound em provedores de internet.

- Configure o resolvedor, redes autorizadas, zonas, registros e perfis de desempenho.
- Revise alterações antes de aplicar e acompanhe métricas, logs e histórico.
- Gerencie acesso administrativo, domínio, certificado e licença da instalação.

## Instalação

Use a [versão-base 1.0.229](https://github.com/adrianomedina-amssoft/amssoft-dns-control/releases/tag/v1.0.229)
para instalar o sistema. Obtenha `release-public.pem` por um canal autenticado
da AMS Soft ou use uma cópia já confiável. Substitua `vX.Y.Z` por `v1.0.229`
e ajuste o caminho da chave. Execute em um diretório novo e pare se a verificação falhar.

```bash
tag=vX.Y.Z
base="https://github.com/adrianomedina-amssoft/amssoft-dns-control/releases/download/$tag"
curl --proto '=https' --proto-redir '=https' -fsSL "$base/install.sh" -o install.sh &&
curl --proto '=https' --proto-redir '=https' -fsSL "$base/install.sh.sig" -o install.sh.sig &&
openssl dgst -sha256 -verify /caminho/confiavel/release-public.pem -signature install.sh.sig install.sh &&
sudo bash ./install.sh --version "$tag"
```

### Atualização de instalações antigas

Para migrar de uma versão anterior à 1.0.229, use a mesma versão-base
por SSH. Se a chave já instalada for confiável, use
`/etc/ams-dns-control/release-public.pem` na verificação.

O instalador identifica o sistema existente, verifica a assinatura com a chave
já instalada e preserva as configurações e o banco, com recuperação automática
em caso de falha. Após essa etapa, as próximas atualizações podem ser feitas
pelo painel. Se a chave instalada não corresponder à da release, interrompa
a operação e contate o suporte.

## Requisitos

- VM ou servidor com Debian 12 `amd64`;
- acesso `root` ou `sudo` para a instalação;
- conexão HTTPS com o GitHub e com o serviço de licenciamento;
- licença comercial válida para liberar as operações e a resolução DNS.

## Primeiro acesso

Depois da instalação, o painel poderá ser aberto pelo endereço IP da VM. Confira
a impressão do certificado inicial no console da VM antes do primeiro acesso.
Para uso diário, configure um subdomínio administrado pelo provedor e emita
um certificado válido para esse nome. O cliente poderá conhecer a interface
e informar sua licença antes de liberar as
operações. Nome do provedor, domínio e email técnico serão configurados no
próprio painel.

## Licenciamento

A avaliação exige autorização do servidor de licenças. A compra confirmada
permite uso permanente e inclui 12 meses de suporte e atualizações. A renovação
é opcional. Sem renovação, o servidor continua funcionando na versão instalada.
Para baixar versões posteriores à base pública, use **Configurações → Atualização**
no painel com a cobertura vigente.

## Suporte e segurança

Para atendimento comercial ou suporte, utilize os canais oficiais da AMS SOFT.
Não publique vulnerabilidades, credenciais, chaves de licença, bancos ou logs
completos em issues públicas. Consulte a [Política de Segurança](SECURITY.md).
