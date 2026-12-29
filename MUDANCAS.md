# COLAB ACE – mudanças em relação ao multiACE

O COLAB ACE é uma versão derivada do **multiACE**, de @decay71 e colaboradores:
https://github.com/decay71/multiACE

Esta é uma versão modificada, distribuída sob a mesma licença, a **GNU GPL
versão 3** (veja o arquivo `LICENSE`, que não foi alterado). Todos os avisos de
copyright e créditos do projeto original e das partes de terceiros foram
mantidos: ace2k (tobecwb), ACE-PRO-v1 NFC UID (Godless50), pesquisa de firmware
do ACE 2 (Simon-CR, MIT) e outros citados no código.

Base: multiACE **v2.00** (pacote `multiace-v2.00.tar.gz`).
Versão do COLAB ACE: **v2.00d**.
Código-fonte do COLAB ACE: https://github.com/colab3doficial/colab-ace
Data das mudanças: 25, 26 e 28/12/2026.

## O que foi alterado

| Arquivo | Mudança |
|---|---|
| `i18n/pt.json` | **Novo.** Tradução completa para português do Brasil (1.586 textos da interface e das mensagens do Klipper, mais os textos novos da tela de secagem). |
| `i18n/en.json` | Acrescentados só os textos novos em inglês (`ui.brand`, `ui.dry`), para servir de reserva nos outros idiomas. Nenhum texto existente foi mudado. |
| `web/frontend/app.js` | Português passa a ser o idioma padrão; nova aba "Secagem" (`dry`) no menu. |
| `web/frontend/index.html` | Marca "COLAB ACE" no topo, no título e na tela de carregamento, com o crédito visível "baseado no multiACE de @decay71" com link para o projeto original; página nova de secagem; `lang="pt-BR"`. |
| `web/frontend/colab.css` | **Novo.** Estilo do crédito e da página de secagem. |
| `web/frontend/manifest.webmanifest` | Nome e descrição do app como COLAB ACE (com o crédito). |
| `web/backend/main.py` | Idioma padrão `pt`; `colab.css` incluído na lista de arquivos com controle de cache; repositório de atualização padrão `colab3doficial/colab-ace` e bloqueio da atualização online (veja abaixo). |
| `klipper/extras/ace.py` | Idioma padrão das mensagens do Klipper: `pt` (era `en`); repositório de atualização padrão `colab3doficial/colab-ace` e o mesmo bloqueio; versão `MULTIACE_VERSION = "2.00d"`; **carga suave** (2.00d, veja abaixo); **trava de impressão** (2.00b, veja abaixo). |
| `config/extended/ace.cfg` | `language: pt` e comentário com os idiomas disponíveis; nova linha `update_repo: colab3doficial/colab-ace` (o único lugar a configurar); descrição das macros de atualização em português. |
| `tools/multiace_update.sh` | Repositório padrão `colab3doficial/colab-ace` e o mesmo bloqueio (sai com código 3 e mensagem em português). |
| `i18n/pt.json` | Textos da área de atualização falam do COLAB ACE. |
| `web/backend/orca_profile.py` | **Impressora COLAB ACE para o OrcaSlicer** (2.00c, veja abaixo). |
| `web/backend/orca_process_colab_ace.json` | **Novo.** Processo "0.20 mm - COLAB ACE" com o "assign and send" do multiACE+ ligado. |
| `VERSION` | `2.00d` (era `2.00`). |

## Carga suave (2.00d)

Testada em 27/12/2026 numa U1 com ACE 2 Pro: 5 cargas e 5 descargas, purga limpa, ponta sem mastigar.

- `config/extended/ace.cfg`: `seat_overshoot_length` 30 -> 10, `extrusion_retry` 7 -> 2, `extrusion_retry_retract` 30 -> 10, `wiggle_scheme` EAEAEAE -> EE.
- `klipper/extras/filament_feed_ace.py`: velocidade da pressão a quente da ponta 20 -> 10 mm/s.
- `klipper/extras/ace_bg_swap.py`: `BG_LOAD_PRESS_SPEED` 20 -> 10 mm/s.

## Impressora COLAB ACE no OrcaSlicer (2.00c)

Na aba Config, o botão **Baixar impressora COLAB ACE** (`/api/orca/bundle`) baixa um arquivo `.orca_printer` com a impressora "Snapmaker U1 COLAB ACE" (8 filamentos: 1-4 = cabeças, 5-8 = slots do ACE; cores atuais dos slots; o endereço da impressora já na conexão) e o processo "0.20 mm - COLAB ACE" com o "assign and send" do plugin multiACE+ ligado. Importa no OrcaSlicer por Arquivo > Importar > Importar configurações. O botão antigo do perfil virtual continua igual.

## Trava de impressão (2.00b)

Um arquivo de várias cores feito no perfil virtual do Orca (filamentos além das 4 cabeças) que chega à impressora **sem** passar pelo "assign and send" do plugin multiACE+ (nem pelo botão G-code do COLAB ACE) é **pausado logo no início**, antes de imprimir, com uma mensagem explicando. Assim as cores não saem trocadas sem a pessoa perceber. "Retomar" imprime o arquivo como está; a trava vale uma vez por impressão. Arquivos de uma cor só e arquivos processados pelo plugin imprimem normalmente. Desliga com `raw_print_guard: False` em `[ace]` no ace.cfg.


## Atualização online

As versões novas são buscadas nas releases de
https://github.com/colab3doficial/colab-ace (`update_repo` no `ace.cfg`).

Para que nenhuma atualização instale o multiACE original por cima do COLAB
ACE, a atualização online fica **desligada** enquanto o `update_repo` do
`ace.cfg` estiver vazio, com um valor de exemplo (`SEU_USUARIO/...`) ou apontar
para o decay71. Endereços estáticos do site do multiACE
(`postapocalyptic-diy.com`) também são recusados. O bloqueio está nos três
lugares que podem chamar a atualização: `ace.py` (`ACE_UPDATE_CHECK` /
`ACE_UPDATE_APPLY`), `main.py` (`/api/update/check` e `/api/update/apply`,
resposta 409) e o próprio `tools/multiace_update.sh`. A forma de verificar o
pacote (asset `multiace-<tag>.tar.gz` com `.sha256`) não foi mudada.

## Número da versão

O atualizador compara só a parte numérica da versão, com uma letra opcional
no fim (`2.00`, `2.00a`, `2.00b`...). Um sufixo como `-colab1` seria ignorado
e a versão nova pareceria igual à instalada. Por isso o COLAB ACE usa
**2.00 + letra**: `2.00a` agora, `2.00b` na próxima. A tag da release no
GitHub tem que ser `v` + esse número (ex.: `v2.00a`), com os arquivos
`multiace-v2.00a.tar.gz` e `multiace-v2.00a.tar.gz.sha256`. Em cada versão
nova, mude o número nos dois lugares: `MULTIACE_VERSION` em
`klipper/extras/ace.py` e o arquivo `VERSION`.

## Página de secagem

Não foi criado nenhum comando novo. A página usa só o que o multiACE já tem:

- **Iniciar secagem**: `ACE_DRY ACE=n TEMP=t DURATION=min`.
- **Parar**: `ACE_STOP_DRYING ACE=n`.
- **Temperatura e secagem automática pela umidade**: `ACE_SET_AUTO_DRY`
  (`TEMP`, `ENABLE`, `RH_START`, `RH_END`).
- **Escolha rápida** (PLA, PETG, TPU): só preenche a temperatura e a duração
  pelos mesmos comandos acima.

O pedido que vai ao ACE é o do próprio multiACE:
`{"method":"drying","params":{"temp","fan_speed","duration"}}` e
`{"method":"drying_stop"}`.

## O que não foi mudado

- O motor (trocas, carregamento, protocolos do ACE, gravação de firmware).
- Os prefixos `[multiACE]` nas mensagens do console e os nomes técnicos
  (macros, `multiace.*` no navegador, pasta `/multiace/`), para não quebrar a
  compatibilidade com instalações e ferramentas existentes.

ACE, ACE Pro, ACE 2 Pro, Anycubic e Kobra são marcas da Anycubic. Snapmaker e
U1 são marcas da Snapmaker. São citadas só para indicar compatibilidade. O
COLAB ACE não tem relação com essas empresas nem com o autor do multiACE.
