# Navegador do bot personalizado (branch `navegador`)

Este fork muda o navegador que os bots usam no computador (Team Computer). A imagem oficial
`ghcr.io/elie222/rakazo/computer` é trocada por uma imagem gerada a partir desta branch. A API, o
worker e a web continuam na imagem oficial `ghcr.io/elie222/rakazo/app`, na mesma versão.

## O que muda

| Mudança | Por quê | Arquivos |
|---|---|---|
| O `agent-browser` nunca liga o domínio `Runtime` do CDP | Com ele ligado, o Chrome serializa os `console.log` da página para o cliente. A página percebe isso (troca `Error.prepareStackTrace` e registra um erro) e marca o navegador como automatizado (`isAutomatedWithCDP`) | `infra/sandboxes/computer/agent-browser-no-runtime-enable.patch`, `Dockerfile` (estágio `agent-browser-builder`), `rakazo-page-browser` |
| O preenchimento de senhas e cartões salvos cria o mundo isolado direto, sem `Runtime.enable` | Mesmo motivo | `infra/sandboxes/computer/page_secrets.py` |
| As janelas maximizadas não cobrem a barra de tarefas | Com a barra coberta, `screen.availHeight` era igual a `screen.height` e a janela tinha a altura da tela. O CreepJS conta isso como "like headless" (`noTaskbar`, `hasVvpScreenRes`) | `infra/sandboxes/computer/fluxbox.init` |

O que continua igual:

- A tela do bot no Rakazo (Xvfb, x11vnc, noVNC). Dá para ver o bot e assumir o controle como antes.
- O tamanho da tela (1280x800) e, portanto, os cliques por coordenada.
- As ferramentas `browser_navigate`, `browser_snapshot` e `browser_act`.

O que deixa de funcionar: o `agent-browser` não coleta mais `console.log` nem erros JavaScript das
páginas. O Rakazo não usa isso.

Efeito visível: uma barra de 30 px embaixo da tela do bot, com o relógio e as janelas abertas.

## Gerar a imagem

```bash
cd infra/sandboxes/computer
docker build --platform linux/amd64 -t rakazo/computer:<tag> .
```

A primeira compilação leva uns 10 minutos (o `agent-browser` é compilado em Rust). As seguintes
reaproveitam o cache.

Conferir que a imagem tem as duas mudanças:

```bash
docker run --rm --entrypoint grep rakazo/computer:<tag> -c AGENT_BROWSER_NO_RUNTIME_ENABLE \
  /usr/local/bin/agent-browser /usr/local/bin/rakazo-page-browser
docker run --rm --entrypoint grep rakazo/computer:<tag> fullMaximization /etc/rakazo/fluxbox/init
```

Esperado: `1` nos dois arquivos e `fullMaximization: false`.

## Integrar no Rakazo (Compose com `docker-compose.images.yml`)

1. Leve a imagem para o servidor. Sem registro:

   ```bash
   docker save rakazo/computer:<tag> | gzip -1 | ssh <servidor> 'gunzip | docker load'
   ```

   Ou publique num registro e faça `docker pull` no servidor.

2. No `.env` do Rakazo (guarde uma cópia antes):

   ```
   RAKAZO_COMPUTER_IMAGE=rakazo/computer
   RAKAZO_COMPUTER_IMAGE_TAG=<tag>
   ```

   Um nome sem registro (como `rakazo/computer`) nunca é baixado pelo supervisor: a imagem precisa
   já estar no Docker do servidor.

3. Recrie os serviços. Só o supervisor muda:

   ```bash
   docker compose --env-file .env -f docker-compose.images.yml -f docker-compose.override.yml \
     up -d --wait --pull never
   ```

4. Os computadores dos bots são recriados sozinhos com a imagem nova no próximo uso da tela. O
   supervisor compara a imagem do container com a configurada. A pasta do bot fica num volume e não
   se perde; o perfil do navegador (logins) também fica.

## Testar

Peça a um bot, com o navegador dele:

| Site | Esperado |
|---|---|
| `bot.sannysoft.com` | tudo "passed"/"ok" |
| `deviceandbrowserinfo.com/are_you_a_bot` | "You are human!", `isAutomatedWithCDP: false` |
| `browserscan.net/bot-detection` | "Normal", inclusive CDP |
| `abrahamjuliot.github.io/creepjs/` | quadro Headless: 0% headless, 0% stealth, cerca de 38% like headless |

Os 38% de "like headless" são o mesmo valor de um Chrome comum de Linux desktop. Os sinais que
sobram (`noWebShare`, `noContentIndex`, `noContactsManager`, `noDownlinkMax`, `prefersLightColor`,
`hasKnownBgColor`) existem em qualquer Chrome de Linux. Falsificá-los faz o CreepJS acusar "lies".

## Voltar à imagem oficial

No `.env`:

```
RAKAZO_COMPUTER_IMAGE=ghcr.io/elie222/rakazo/computer
RAKAZO_COMPUTER_IMAGE_TAG=<mesma versão de RAKAZO_IMAGE_TAG, ex.: v0.30.0>
```

Depois repita o passo 3. Os computadores voltam à imagem oficial no próximo uso.

## Atualizar para uma versão nova do Rakazo

A imagem do computador deve sair da mesma versão que a imagem `app` em uso.

```bash
git fetch upstream --tags
git switch navegador
git rebase vX.Y.Z           # a nova versão estável
```

- Conflito em `infra/sandboxes/computer/Dockerfile`: mantenha o estágio `agent-browser-builder` e o
  `COPY --from=agent-browser-builder`, e aceite o resto da versão nova.
- Se a versão nova trocar a versão do `agent-browser` em `install-agent-browser.sh`, atualize
  `AGENT_BROWSER_VERSION` e `AGENT_BROWSER_COMMIT` no Dockerfile (o commit é o da tag
  `v<versão>` em `vercel-labs/agent-browser`). Se o patch não aplicar, refaça a mesma mudança:
  cada `send_command_no_params("Runtime.enable", ...)` fica dentro de `if runtime_enable_allowed()`.
- Gere a imagem, teste e integre como acima, trocando `RAKAZO_IMAGE_TAG` para `vX.Y.Z` no mesmo
  momento.
