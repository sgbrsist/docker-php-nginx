---
tags: [sgbr, nexus, docker, registry, php-nginx]
updated: 2026-12-18
---

# Guia: publicar e consumir imagens base no Nexus da SGBr

Guia para buildar, taguear, publicar e consumir as imagens base `sgbrsist/php-nginx` no registry Nexus da SGBr. O processo vale para qualquer imagem **base** (as imagens finais dos projetos seguem outro fluxo, pelos runners).

Atualizado em 2026-12-18 para o fluxo vigente de push de imagens base (decisão de 2026-11-16, documentada no vault em `20_Areas/SGBr_Infra/deploy/sgbr-registry-nexus.md`, seção "Push de imagens base"). **A versão anterior deste guia mandava publicar em `192.168.138.92:8323` (HTTP). Não use mais esse endereço.**

> Itens marcados **(a confirmar)** ainda não foram validados. Nunca grave senha ou token neste documento, apenas onde ele mora.

## 1. Visão geral

```
Dockerfile ──build (linux/amd64)──▶ imagem local ──confere PHP + nginx -t──▶ docker push
                                                                                │
        projetos (FROM ...) ◀── pull anônimo: registry.sgbr.com.br ◀── Nexus ◀─┘  push-registry.sgbr.com.br
```

O processo é **manual**, rodado da máquina de quem publica. Não há pipeline de CI publicando estas imagens. Os workflows de `.github/workflows/` são herdados do upstream `trafex/php-nginx`: disparam em `master` (este repo usa `main`), apontam para o Docker Hub do upstream e **não** publicam no Nexus.

| Item | Valor |
|---|---|
| Host de push | `push-registry.sgbr.com.br` (DNS-only, aponta para a .92, TLS) |
| Host de pull | `registry.sgbr.com.br` (alias `public-images.sgbr.com.br`), pull anônimo |
| Namespace | `sgbrsist` |
| Repositório no Nexus | `docker-public-repo` (imagens base) |
| Usuário de push | `base-publisher` (role `publisher`: add/edit, **sem delete**) |
| Quem consegue publicar | só quem está na LAN ou na VPN do pfSense (`10.10.50.0/24`), por IP + usuário. Sem mTLS |

## 2. Pré-requisitos

1. Docker com `buildx`.
2. **Estar na VPN certa.** Use a OpenVPN do pfSense (UDP 21312), que dá cliente `10.10.50.x` e rota para a rede do Nexus. A outra VPN interna (`vpn.sgbr.com.br:29901`, cliente `172.16.1.x`, túnel completo) **não tem rota** para a rede do Nexus: com ela ligada o push dá timeout mesmo "estando na VPN". O IP externo que o `ipify` mostra não diz qual VPN é.
3. Login do `base-publisher`. A senha **não está neste documento**: fica no `~/.docker/config.json` (ou no keychain) de quem publica (vault: `inventario/bancos-e-segredos.md`).

## 3. Conferir rede e login

```bash
ifconfig | grep 'inet 10.10.50.'                        # deve mostrar seu IP da VPN
nc -z 192.168.138.92 443 && echo "nexus alcançável"
curl -s -o /dev/null -w '%{http_code}\n' https://push-registry.sgbr.com.br/v2/   # 401 = vivo (pede login)
docker login push-registry.sgbr.com.br -u base-publisher
```

Em scripts, passe a senha por `--password-stdin` (não pela linha de comando, que vai para o histórico do shell):

```bash
echo "$NEXUS_PASSWORD" | docker login push-registry.sgbr.com.br -u base-publisher --password-stdin
```

Não é mais preciso configurar `insecure-registries`: o acesso é por HTTPS. Também:

- **Não use `/etc/hosts` no Mac.** O Docker Desktop ignora esse arquivo, e o `registry.` tem AAAA (vai pela Cloudflare e leva 403).
- **Não use `192.168.138.92:8323`.** É a porta HTTP direta do Nexus; está na lista de pendências para ser fechada.

## 4. Convenção de nomes e tags

```
push-registry.sgbr.com.br/sgbrsist/php-nginx:8.4-pgsql     # push
registry.sgbr.com.br/sgbrsist/php-nginx:8.4-pgsql          # pull
```

A tag é `<versão-php>-<banco>`, mas **o nome da pasta nem sempre é o da tag**:

| Pasta | Tag | Conteúdo |
|---|---|---|
| `<versão>/pgsql` | `<versão>-pgsql` | PHP + extensões PostgreSQL |
| `<versão>/mariadb` | `<versão>-mariadb` | PHP + extensões MariaDB/MySQL |
| `<versão>/pg-mdb` | `<versão>-pgsql_mdb` | PHP + PostgreSQL e MariaDB (8.3 em diante). **Underscore, não `pg-mdb`.** |

Tags publicadas em 2026-12-18: `7.3`, `7.3-mariadb`, `7.3-pgsql`, `7.4`, `7.4-mariadb`, `7.4-pgsql`, `8.0`, `8.0-mariadb`, `8.0-pgsql`, `8.1`, `8.1-mariadb`, `8.1-pgsql`, `8.2-pgsql`, `8.3-mariadb`, `8.3-pgsql`, `8.3-pgsql_mdb`, `8.4-mariadb`, `8.4-pgsql`, `8.4-pgsql_mdb`, `8.5-mariadb`, `8.5-pgsql`, `8.5-pgsql_mdb`, `latest`. As versões 7.3 a 8.1 estão em fim de vida e não recebem releases.

Pegadinhas:

- **Não existe a tag `8.2-mariadb`.** E as pastas `8.2/mariadb` e `8.3/mariadb` instalam `php81` sobre Alpine 3.17: a tag `8.3-mariadb` publicada é **PHP 8.1 por dentro**. Decisão de 2026-12-18: manter como está e revisitar quando o `php82` sair do `testing` do Alpine.
- Nunca publique `pg-mdb` como nome de tag: os projetos consomem `pgsql_mdb`.

Para versões imutáveis, adicione também uma tag de versão, por exemplo `8.4-pgsql-8.4.29`. Isso permite rollback, já que sobrescrever uma tag perde a imagem anterior **(sugestão, ainda não praticado)**.

## 5. De onde vem o PHP em cada imagem

Isso decide se "só recompilar" basta num release de segurança. O PHP vem de uma de duas fontes:

- **`FROM alpine` + `apk add phpNN`:** vale a versão que o Alpine empacotou para aquela release do Alpine.
- **`FROM php:X.Y-fpm-alpineN` (imagem oficial) + `apk add phpNN` por cima:** a imagem tem o PHP oficial em `/usr/local/bin/php` **e** o do Alpine em `/usr/bin/phpNN` e `php-fpmNN`. Os dois precisam estar na versão alvo.

Estado em 2026-12-18:

| Pasta | Base | Alpine |
|---|---|---|
| `8.2/pgsql` | alpine + `php82` | 3.22 (o último com `php82`) |
| `8.2/mariadb`, `8.3/mariadb` | alpine + `php81` | 3.17 |
| `8.3/pgsql`, `8.3/pg-mdb` | alpine + `php83` | 3.25 |
| `8.4/pgsql` | alpine + `php84` | 3.25 |
| `8.4/mariadb`, `8.4/pg-mdb` | `php:8.4-fpm-alpine3.25` + `php84` | 3.25 |
| `8.5/pgsql` | alpine + `php85` | 3.25 |
| `8.5/mariadb`, `8.5/pg-mdb` | `php:8.5-fpm-alpine3.25` + `php85` | 3.25 |

A versão do Alpine fica no `ARG ALPINE_VERSION` da primeira linha de cada Dockerfile.

## 6. Publicar uma imagem

O contexto de build é sempre a **raiz do repo** (`.`), porque os Dockerfiles copiam `config/`.

**Sempre `--platform linux/amd64`.** Em Mac com Apple Silicon o build padrão sai `arm64`, e os servidores rodam `amd64`. Todas as imagens publicadas são amd64. Não publique multi-arch por enquanto: os pacotes do Alpine para `aarch64` costumam sair **uma versão atrás** dos de `x86_64`, então a variante arm64 teria PHP desatualizado sem ninguém notar.

O script abaixo builda, **confere a versão do PHP e a config do nginx antes do push** e só então publica. Se a versão não bater, ele para sem publicar. Salve como `publicar.sh` e rode da raiz do repo:

```bash
#!/usr/bin/env bash
# Uso: ./publicar.sh <pasta> <versao-php-alvo>      ex.: ./publicar.sh 8.5/pg-mdb 8.5.14
# DRY_RUN=1 faz tudo menos o push.
set -euo pipefail

dir="$1"; want="$2"
nn="$(echo "${dir%%/*}" | tr -d .)"                  # 8.5 -> 85
tag="${dir/\//-}"; tag="${tag/pg-mdb/pgsql_mdb}"     # 8.5/pg-mdb -> 8.5-pgsql_mdb
ref="push-registry.sgbr.com.br/sgbrsist/php-nginx:${tag}"

docker build --pull --platform linux/amd64 -t "$ref" -f "$dir/Dockerfile" .

# versões distintas de php (cli do Alpine, fpm e, nas híbridas, o php oficial)
got="$(docker run --rm --platform linux/amd64 --entrypoint sh "$ref" -c "
  /usr/bin/php$nn -v | head -1 | awk '{print \$2}'
  php-fpm$nn -v | head -1 | awk '{print \$2}'
  if [ -x /usr/local/bin/php ]; then /usr/local/bin/php -v | head -1 | awk '{print \$2}'; fi
" | sort -u | xargs)"
[ "$got" = "$want" ] || { echo "PHP [$got] != $want: NÃO publico $ref" >&2; exit 1; }

docker run --rm --platform linux/amd64 --user root --entrypoint nginx "$ref" -t

[ "${DRY_RUN:-0}" = 1 ] && { echo "DRY_RUN: $ref passou nas verificações"; exit 0; }
docker push "$ref"
echo "publicada: $ref (php $want)"
```

Várias variantes de uma vez:

```bash
./publicar.sh 8.4/pgsql   8.4.29
./publicar.sh 8.4/mariadb 8.4.29
./publicar.sh 8.4/pg-mdb  8.4.29
```

Sobrescrever uma tag existente no `docker-public-repo` funciona (confirmado em 2026-12-18). Nas imagens finais (`docker-repo`) o redeploy é desabilitado, mas isso é outro fluxo.

## 7. Release de segurança do PHP: checklist

Quando sair release de segurança, **não presuma que recompilar já traz a versão nova**: o Alpine e a imagem oficial atrasam. O build abaixo só gera a versão nova depois que a fonte atualizar.

1. **Versão nova por branch** (php.net):
   ```bash
   for v in 8.2 8.3 8.4 8.5; do curl -s "https://www.php.net/releases/index.php?json&version=$v" | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["version"], d["date"])'; done
   ```
2. **O que o Alpine já empacotou**, por branch e **em x86_64** (não olhe `aarch64`, que atrasa):
   ```bash
   curl -s https://dl-cdn.alpinelinux.org/alpine/v3.25/community/x86_64/APKINDEX.tar.gz | tar -xzO APKINDEX \
     | awk '/^P:php8[2-5]$/{p=$0} /^V:/{if(p){print p, $0; p=""}}'
   ```
   Olhe também as branches mais novas do Alpine antes de concluir que "ainda não saiu": a versão nova costuma aparecer primeiro na branch mais recente (ex.: 3.25) e só depois nas mais antigas.
3. **Imagem oficial** (para as híbridas): a tag existir no Docker Hub, por exemplo `8.5.14-fpm-alpine3.25` (`curl -s https://hub.docker.com/v2/repositories/library/php/tags/8.5.14-fpm-alpine3.25`; tag inexistente devolve `404`). A fonte das tags é o `versions.json` de `docker-library/php`.
4. **Alpine em fim de vida não recebe o fix.** Use só branches suportadas. Fim de suporte: 3.21 em 2026-11-01; 3.22 em 2027-05-01; 3.23 em 2027-11-01; 3.24 em 2028-06-01; 3.25 em 2028-11-01.
5. **`php82` só existe no Alpine 3.22 (stable)** e, na versão nova, apenas no `edge/testing`. Não misture `testing` numa base estável (traz libs do edge). O PHP 8.2 entra em fim de vida em 2026-12-31.
6. Suba o `ARG ALPINE_VERSION` onde for preciso. Atenção: no Alpine 3.25 o pacote `php85` já cria `/usr/bin/php`; o `ln -s` do Dockerfile falha com "File exists", por isso usa `ln -sf`.
7. Rode `publicar.sh` com `DRY_RUN=1` em todas as imagens. O build local precisa ser `linux/amd64`, igual ao publicado.
8. Com tudo passando, publique (seção 6) e verifique (seção 8). Avise os projetos: a troca de Alpine muda também o nginx e as libs do sistema.

## 8. Verificar a publicação

Confira com `docker pull`, não com `docker manifest inspect` (nas VMs Debian 10 o Docker é antigo, e no runner o `manifest inspect` não lê a chave de cliente).

```bash
docker pull --platform linux/amd64 push-registry.sgbr.com.br/sgbrsist/php-nginx:8.4-pgsql
docker run --rm --platform linux/amd64 --entrypoint php84 push-registry.sgbr.com.br/sgbrsist/php-nginx:8.4-pgsql -v | head -1

# lista de tags (use -4: veja a pegadinha de IPv6 na seção 10)
curl -4 -s https://registry.sgbr.com.br/v2/sgbrsist/php-nginx/tags/list
```

Também dá para conferir na UI do Nexus: Browse → `docker-public-repo` → `sgbrsist/php-nginx`.

## 9. Consumir em outros projetos

No `Dockerfile` do projeto:

```dockerfile
FROM registry.sgbr.com.br/sgbrsist/php-nginx:8.4-pgsql
# o alias public-images.sgbr.com.br aponta para o mesmo repositório
```

Sempre fixe a tag da variante. Evite `latest` ou tag omitida, senão o build muda sem aviso quando alguém publicar.

O pull é **anônimo**. Quem faz o build precisa alcançar o `registry.sgbr.com.br`:

- **Máquina de dev:** LAN ou VPN do pfSense (seção 2).
- **Runner e VMs:** o IP de saída precisa estar na Cloudflare List `sgbr_ips`. Faltando, o pull dá `403` com `server: cloudflare`.

## 10. Troubleshooting

| Sintoma | Causa provável | Correção |
|---|---|---|
| Timeout, `connection refused` ou `curl` com código `000` no `push-registry` | VPN errada (`172.16.1.x`, sem rota) ou fora da LAN/VPN | Conectar a OpenVPN do pfSense (`10.10.50.x`); testar `nc -z 192.168.138.92 443` |
| `403` no push | IP fora da LAN/`10.10.50.0/24`, ou o nome resolveu pela Cloudflare | Usar `push-registry.sgbr.com.br` (só A, sem AAAA); sem `/etc/hosts`; conferir a VPN |
| `403` com `server: cloudflare` no pull | IP de saída fora da `sgbr_ips`. **Com a VPN do pfSense o Mac sai por IPv6 de casa**, porque a VPN não leva IPv6 | Pendência de infra (IPv6 na VPN ou IP na lista). Teste com `curl -4`; ou desligue o IPv6 no cliente |
| `denied` ou `unauthorized` no push | Sem login, login expirado ou usuário errado | `docker login push-registry.sgbr.com.br -u base-publisher` |
| `no matching manifest for linux/amd64` ao rodar no servidor | Imagem buildada em `arm64` (Apple Silicon) | `--platform linux/amd64` (seção 6) |
| `no matching manifest for linux/arm64` no Mac | As imagens base são só amd64 | `--platform linux/amd64` no `build`/`run` do dev |
| Rebuild saiu com PHP antigo; `publicar.sh` recusa | Alpine ou Docker Hub ainda não atualizaram, ou a verificação foi em arm64 | Seção 7 |
| `ln: /usr/bin/php: File exists` no build | No Alpine 3.25 o pacote `php85` já cria `/usr/bin/php` | `ln -sf` |
| `unable to select packages: php82` | Alpine 3.23 ou mais novo não tem `php82` | Ficar no 3.22 |
| `400`/`409` ao sobrescrever tag | Redeploy desabilitado no repositório | No `docker-public-repo` sobrescrever funcionou (2026-12-18); senão, usar tag nova ou ajustar a policy no Nexus **(a confirmar)** |
| Push lento ou falha em camadas grandes | Limite de upload no proxy ou disco do Nexus cheio | Verificar espaço do Nexus e limites do nginx |
| Projeto pega versão antiga | Cache local do Docker | `docker pull` explícito ou `docker build --pull` |

Teste rápido de saúde do registry (`401` = vivo, pede login):

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://push-registry.sgbr.com.br/v2/
```

## 11. Boas práticas e riscos

- **Não use `latest` em produção.** Fixe a variante e, quando possível, uma tag de versão.
- **A imagem base entra no build de todos os produtos.** Quem tem a senha do `base-publisher` e acesso à LAN/VPN publica uma imagem usada por todos (risco aceito no vault). Use senha forte e mantenha o usuário sem permissão de delete.
- **Publicação manual depende de uma pessoa:** não há trilha de auditoria nem build reproduzível. Meta: pipeline (runner `srv-pipeline`) com credencial de serviço em vez de conta pessoal.
- **Limpeza:** a policy `docker-hom-30d` roda só no `docker-repo` (tags `hom-*`). Não ligue limpeza no `docker-public-repo`, onde estão as imagens base.
- **Porta 8323 HTTP:** segue aberta para a LAN e está na lista de pendências para ser fechada. Não crie dependência dela.
- **Workflows do upstream:** `.github/workflows/build.yaml` e `dockerhub-description.yaml` ainda apontam para `trafex/php-nginx` no Docker Hub e não refletem o fluxo atual. Remover ou substituir por um workflow que publique no Nexus.

## 12. Checklist rápido

- [ ] VPN do pfSense ligada (`ifconfig | grep 'inet 10.10.50.'`) e `nc -z 192.168.138.92 443`
- [ ] `docker login push-registry.sgbr.com.br -u base-publisher`
- [ ] Versão nova existe na fonte (Alpine **x86_64** e/ou Docker Hub), seção 7
- [ ] `ARG ALPINE_VERSION` em branch suportada do Alpine
- [ ] `DRY_RUN=1 ./publicar.sh <pasta> <versão>` passou em todas as imagens
- [ ] Tag de destino correta (`pg-mdb` vira `pgsql_mdb`)
- [ ] `./publicar.sh <pasta> <versão>` e `docker pull` para validar
- [ ] Avisar os projetos se a mudança for breaking (ex.: troca de Alpine)
