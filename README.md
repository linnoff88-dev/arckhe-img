# inemaimg

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


> Servidor local multi-modelo de **geraÃ§Ã£o e ediÃ§Ã£o de imagens** com
> hot-swap entre Qwen-Edit, FLUX.2 e ERNIE, exposto como API HTTP e
> playground web. Roda em Docker no DGX Spark (GB10), consumido pelo
> [timesmkt3](https://github.com/inematds/timesmkt3) como drop-in de
> provider de imagens.

![status](https://img.shields.io/badge/status-MVP-ff9f43) ![licenÃ§a](https://img.shields.io/badge/licen%C3%A7a-projeto_interno-lightgrey) ![pytorch](https://img.shields.io/badge/pytorch-2.11%20(NGC%2026.03)-ee4c2c) ![gpu](https://img.shields.io/badge/gpu-Blackwell%20GB10-76b900)

## Sobre o projeto

O **inemaimg** nasceu de uma necessidade concreta do timesmkt3: tÃ­nhamos
que gerar centenas de imagens por semana pra campanhas de marketing,
pagando por chamadas em APIs como Kie.ai, Pollinations e OpenAI â€”
cada uma com licenÃ§as, preÃ§os e limites de rate diferentes. Com a
chegada do **DGX Spark (GB10 Grace-Blackwell Superchip)** com 119 GB
de memÃ³ria unificada, ficou inviÃ¡vel *nÃ£o* rodar tudo local.

O servidor resolve trÃªs problemas de uma vez:

1. **Multi-modelo sob demanda** â€” uma mesma API expÃµe 4 modelos de
   imagem com perfis complementares (velocidade, qualidade, licenÃ§a
   comercial) e troca entre eles em memÃ³ria conforme a requisiÃ§Ã£o.
2. **Licenciamento claro** â€” Qwen-Edit-2511 (Apache 2.0) e ERNIE
   (aberta) pra uso comercial; FLUX.2-klein e FLUX.2-dev (non-commercial)
   pra iteraÃ§Ã£o rÃ¡pida e render premium durante o dev.
3. **Drop-in pra o timesmkt3** â€” um `generateImage(outputPath, prompt,
   model, aspect)` que substitui qualquer outro provider sem mexer
   nos call-sites.

**Stack:** Python 3.12 + FastAPI + diffusers (git main) + PyTorch 2.11
(NGC `26.03-py3` arm64-sbsa) + Docker Compose.

**Arquitetura resumida:**

```
   timesmkt3 / curl / browser
            â”‚
            â–¼
  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
  â”‚  FastAPI gateway  â”‚  â†’ /health /models /generate
  â”‚  asyncio.Lock GPU â”‚
  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
            â”‚  (hot swap quando o modelo pedido != carregado)
            â–¼
  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
  â”‚  Model Registry   â”‚
  â”‚  qwen-edit-2511   â”‚  â† Apache 2.0, motor principal (prewarm)
  â”‚  flux2-klein      â”‚  â† non-commercial, 4 steps, o mais rÃ¡pido
  â”‚  ernie            â”‚  â† aberta, T2I puro
  â”‚  flux2-dev        â”‚  â† non-commercial, 4-bit, premium
  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
            â–¼
  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
  â”‚  NVIDIA GB10      â”‚  119 GB memÃ³ria unificada, sm_120
  â”‚  1 modelo quente  â”‚  (registry Ã© trivialmente extensÃ­vel
  â”‚                   â”‚   pra multi-hot no futuro)
  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

Mais contexto:
- VisÃ£o, decisÃµes de arquitetura, roadmap â†’ [`PROJETO.md`](./PROJETO.md)
- ComparaÃ§Ã£o tÃ©cnica dos modelos, VRAM, licenÃ§as â†’ [`MODELOS.md`](./MODELOS.md)
- HistÃ³rico de integraÃ§Ã£o com o timesmkt3 â†’ [`timesmkt3.md`](./timesmkt3.md)
- Guia de prompting + parÃ¢metros do FLUX.2-klein â†’ [`docs/flux2-klein.md`](./docs/flux2-klein.md)
- Adaptar o MESMO prompt por provedor/modelo (locais medidos; nuvem marcada como nÃ£o verificada) â†’ [`docs/prompt-por-provedor.md`](./docs/prompt-por-provedor.md)
- Comparativo de qualidade, steps e fluxo recomendado â†’ [`docs/comparativo-modelos.md`](./docs/comparativo-modelos.md)

## InstalaÃ§Ã£o

### 1. Requisitos de hardware e sistema

| Item | Alvo deste projeto | MÃ­nimo pra rodar |
|---|---|---|
| GPU | NVIDIA GB10 (Blackwell, sm_120) | qualquer GPU com â‰¥ 24 GB VRAM |
| Arquitetura | arm64-sbsa (NGC 26.03 tem build oficial) | x86_64 tambÃ©m funciona, mas precisa swapar a base image pro build amd64 correspondente |
| RAM | 119 GB unificada (GB10) | 32 GB + 24 GB VRAM discreta |
| Disco | ~100 GB livres em `~/.cache/huggingface` | ~50 GB mÃ­nimo (sÃ³ Qwen-Edit + FLUX.2-klein) |
| Driver NVIDIA | 580.x+ (CUDA 13) | 550.x+ (CUDA 12.4) |
| Docker | Compose v2 + NVIDIA Container Toolkit ou CDI | idem |
| SO | Linux (testado em Ubuntu 24.04 kernel 6.14 NVIDIA) | qualquer Linux com suporte ao nvidia runtime |

> **Nota sobre Blackwell / sm_120:** o PyTorch 2.7 do NGC `25.03-py3`
> tinha kernels ausentes pra vÃ¡rias operaÃ§Ãµes em sm_120 e caÃ­a em
> fallbacks lentos (uma geraÃ§Ã£o de 4 steps demorava ~290s). O bump
> pro NGC `26.03-py3` (PyTorch 2.11) resolveu isso â€” mesma geraÃ§Ã£o
> agora roda em ~31s. Se vocÃª for reimplantar noutra base image,
> valide com um smoke test antes e leia `loaders/_blackwell_shims.py`
> pra entender o workaround do `nvrtc` que ainda estÃ¡ ativo.

### 2. PrÃ©-requisitos no host

```bash
# Verificar GPU + driver
nvidia-smi

# Verificar Docker com acesso a GPU (NVIDIA Container Toolkit)
docker run --rm --gpus all nvcr.io/nvidia/pytorch:26.03-py3 nvidia-smi
# Se esse comando retornar um nvidia-smi vÃ¡lido, a stack do host estÃ¡ OK.

# Verificar espaÃ§o livre pro cache de modelos
df -h ~/.cache/huggingface || df -h $HOME
```

Se o segundo comando falhar com erro de runtime, instale o
[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
antes de continuar.

### 3. Clonar e entrar no diretÃ³rio

```bash
git clone git@github.com:inematds/inemaimg.git
cd inemaimg
```

Estrutura que vocÃª vai ver:

```
inemaimg/
â”œâ”€â”€ server.py                  # FastAPI + registry + asyncio lock
â”œâ”€â”€ loaders/
â”‚   â”œâ”€â”€ _blackwell_shims.py    # workaround de nvrtc pra sm_120
â”‚   â”œâ”€â”€ qwen_edit.py           # motor principal (Apache 2.0)
â”‚   â”œâ”€â”€ ernie.py               # text-to-image aberto
â”‚   â”œâ”€â”€ flux2_klein.py         # T2I + edit, 4 steps (non-commercial)
â”‚   â””â”€â”€ flux2_dev.py           # T2I premium 4-bit (non-commercial)
â”œâ”€â”€ web/index.html             # playground servido em /
â”œâ”€â”€ Dockerfile                 # base NGC 26.03-py3 arm64-sbsa
â”œâ”€â”€ docker-compose.yml
â”œâ”€â”€ requirements.txt
â”œâ”€â”€ PROJETO.md  MODELOS.md  timesmkt3.md  README.md
```

### 4. Autenticar no HuggingFace (obrigatÃ³rio pros modelos gated)

FLUX.2-klein e FLUX.2-dev sÃ£o gated â€” exigem aprovaÃ§Ã£o na pÃ¡gina do
modelo **e** um token HF exportado pro container. Ver a seÃ§Ã£o
[Acesso a modelos gated (FLUX.2)](#acesso-a-modelos-gated-flux2) abaixo
pro passo-a-passo completo. Se vocÃª sÃ³ vai usar `qwen-edit-2511` ou
`ernie`, **pule essa etapa**: eles sÃ£o pÃºblicos.

Jeito rÃ¡pido, assumindo que vocÃª jÃ¡ aprovou os gates e jÃ¡ rodou
`huggingface-cli login` no host:

```bash
export HF_TOKEN=$(cat ~/.cache/huggingface/token)
```

O `docker-compose.yml` jÃ¡ faz `HF_TOKEN=${HF_TOKEN:-}`, entÃ£o qualquer
valor exportado no shell Ã© passado pro container. Se a variÃ¡vel nÃ£o
estiver setada, sÃ³ os modelos pÃºblicos carregam.

### 5. Primeiro boot (build + download dos pesos)

```bash
docker compose up -d --build
docker compose logs -f
```

O que acontece internamente:

1. **Build da imagem** (~10 min na primeira vez, 2â€“3 min nas seguintes).
   A base NGC `26.03-py3` arm64-sbsa tem ~20 GB â€” o pull ocupa mais
   tempo que o build em si.
2. **Prewarm assÃ­ncrono do Qwen-Edit-2511** (`INEMAIMG_PREWARM=qwen-edit-2511`
   no compose). Na primeira subida, baixa **~40 GB de pesos** via
   hf_transfer. Em uma conexÃ£o tÃ­pica residencial isso leva **~10â€“20 min**;
   em fibra empresarial, ~5 min. Os modelos ficam cacheados em
   `~/.cache/huggingface` (volume montado), entÃ£o boots seguintes nÃ£o
   re-baixam nada â€” sÃ³ carregam pra VRAM em ~4 min.
3. **`/health` responde imediatamente** mesmo durante o download â€” o
   prewarm roda em task separada. VocÃª pode pollar o campo
   `prewarm_status` atÃ© ele virar `ready`:

```bash
# Em outro terminal enquanto o boot acontece:
watch -n 2 'curl -s localhost:8000/health | python3 -m json.tool'
```

Estados possÃ­veis do `prewarm_status`:
- `running` â†’ download ou load em andamento, esperar
- `ready` â†’ primeira geraÃ§Ã£o vai rodar na hora
- `failed` â†’ olhar `prewarm_error` no JSON e `docker compose logs inemaimg`

### 6. Verificar que estÃ¡ tudo funcionando

```bash
# 1. Health check
curl -s localhost:8000/health | python3 -m json.tool
# Deve retornar prewarm_status: ready e gpu_memory_allocated_gb > 0

# 2. Listar modelos
curl -s localhost:8000/models | python3 -m json.tool

# 3. Playground no browser
#    Abra: http://localhost:8000/  (ou o IP do host na LAN)
```

Na UI vocÃª vai ver:
- Badge verde "pronto â€” qwen-edit-2511 Â· 53.79 GB" no canto superior direito
- Select com os 4 modelos disponÃ­veis
- Controles de prompt, tamanho, steps, cfg, seed
- HistÃ³rico persistente das suas geraÃ§Ãµes

### 7. Smoke test real (opcional mas recomendado)

Dispara uma geraÃ§Ã£o simples de 4 steps no Qwen-Edit pra confirmar que
a GPU tÃ¡ processando de verdade:

```bash
python3 - <<'PY'
import base64, io, json, urllib.request
from PIL import Image, ImageDraw

img = Image.new("RGB", (384, 384), (40, 60, 130))
ImageDraw.Draw(img).rectangle([96, 96, 288, 288], fill=(220, 180, 40))
buf = io.BytesIO(); img.save(buf, format="PNG")
b64 = base64.b64encode(buf.getvalue()).decode()

req = urllib.request.Request(
    "http://localhost:8000/generate",
    data=json.dumps({
        "model": "qwen-edit-2511",
        "prompt": "change the yellow square into a red circle",
        "images": [b64],
        "steps": 4,
        "seed": 42,
    }).encode(),
    headers={"content-type": "application/json"},
)
with urllib.request.urlopen(req, timeout=900) as r:
    j = json.loads(r.read())
    print(f"OK: {j['generation_time_s']}s on {j['model_used']}, vram {j['gpu_memory_allocated_gb']} GB")
    with open("/tmp/inemaimg_smoke.png", "wb") as f:
        f.write(base64.b64decode(j["image"]))
print("saved /tmp/inemaimg_smoke.png")
PY
```

Tempos esperados no GB10:
- **4 steps em 384Â²**: ~30s (primeira vez, ~31s; subsequentes, ~25s)
- **40 steps em 1024Â²** (recomendado do Qwen): ~3â€“4 min
- **4 steps em 512Â²** no FLUX.2-klein: alguns segundos (depois que
  terminar de baixar os ~35 GB do klein)

### 8. Parar, reiniciar, troubleshoot

```bash
# Parar
docker compose down

# Reiniciar preservando o cache HF
docker compose restart

# Rebuild da imagem (necessÃ¡rio sÃ³ quando mexe em server.py, loaders/,
# Dockerfile ou requirements.txt â€” arquivos em web/ sÃ£o volume mount
# e atualizam na hora)
docker compose up -d --build

# Logs ao vivo
docker compose logs -f

# Entrar no container pra debugar
docker compose exec inemaimg bash
```

Causas comuns de falha no boot:

| Sintoma | Causa provÃ¡vel | Fix |
|---|---|---|
| `prewarm_status: failed` | `INEMAIMG_PREWARM` aponta pra um id fora do registry | conferir `server.py:REGISTRY` e corrigir o compose |
| `403 Forbidden` no download | modelo gated sem `HF_TOKEN` | ver seÃ§Ã£o [Acesso a modelos gated](#acesso-a-modelos-gated-flux2) |
| `CUDA out of memory` | outro processo segurou a GPU | `nvidia-smi` â†’ matar processo; ou ajustar `USE_CPU_OFFLOAD=True` no loader |
| `nvrtc: invalid value for --gpu-architecture` | base image sem kernels pra sm_120 | **nÃ£o deveria acontecer no 26.03**; se acontecer, o shim em `loaders/_blackwell_shims.py` jÃ¡ cobre o caso conhecido â€” abrir issue descrevendo a op que falhou |
| `/health` trava durante geraÃ§Ã£o | versÃ£o antiga rodando `pipe()` no event loop | o fix jÃ¡ estÃ¡ no `main` (executor), puxar `git pull && docker compose up -d --build` |

## Subir o serviÃ§o (quick reference)

```bash
# 1. (primeira vez) exportar token do HF pra repos gated
export HF_TOKEN=$(cat ~/.cache/huggingface/token)  # ou hf_xxx direto

# 2. subir
docker compose up -d --build

# 3. acompanhar logs enquanto o prewarm acontece
docker compose logs -f
```

O primeiro boot faz download dos pesos do modelo prÃ©-aquecido (`qwen-edit-2511`,
~40 GB). Boots seguintes reusam o cache em `~/.cache/huggingface`.

- **UI de teste:** http://localhost:8000/
- **API:** http://localhost:8000/health, `/models`, `/generate`

## Endpoints

### `GET /health`
```json
{
  "status": "ok",
  "loaded_model": "qwen-edit-2511",
  "prewarm_status": "ready",
  "prewarm_error": null,
  "gpu_memory_allocated_gb": 53.79,
  "cuda_available": true
}
```
`prewarm_status` Ã© um de `idle | running | ready | failed`. O prewarm roda
assÃ­ncrono â€” o `/health` responde imediatamente no boot e vocÃª pode pollar
essa chave atÃ© virar `ready`.

### `GET /models`
Lista modelos disponÃ­veis no registry e qual estÃ¡ atualmente carregado.

### `POST /models/load`
PrÃ©-carrega um modelo especÃ­fico. Ãštil pra aquecer antes de uma rajada.
```json
{ "model": "flux2-klein" }
```

### `POST /generate`
Gera uma imagem. Troca o modelo em memÃ³ria se necessÃ¡rio (custa o swap).
```json
{
  "model": "qwen-edit-2511",
  "prompt": "coloque o produto na cozinha, luz quente",
  "images": ["<base64 PNG/JPEG>", "..."],
  "steps": 40,
  "true_cfg_scale": 4.0,
  "seed": 42
}
```
Retorna:
```json
{
  "image": "<base64 PNG>",
  "model_used": "qwen-edit-2511",
  "generation_time_s": 205.4,
  "gpu_memory_allocated_gb": 53.81
}
```

## Modelos registrados

| ID | Tipo | LicenÃ§a | Notas |
|---|---|---|---|
| `qwen-edit-2511` | EdiÃ§Ã£o + multi-imagem | Apache 2.0 | Motor principal. Exige 1â€“3 imagens de referÃªncia. |
| `ernie` | Text-to-image puro | Aberta | Rejeita `images`. |
| `flux2-klein` | T2I + ediÃ§Ã£o, 4 steps | FLUX **Non-Commercial** | AtÃ© 4 ref images. `guidance_scale` ignorado (fixo 1.0). Sem `negative_prompt`. [Guia completo](./docs/flux2-klein.md). |
| `flux2-dev` | T2I premium, 4-bit | FLUX **Non-Commercial** | Usa `diffusers/FLUX.2-dev-bnb-4bit`. Gated. |

> **Aviso de licenÃ§a:** `flux2-klein` e `flux2-dev` sÃ£o FLUX Non-Commercial.
> Se o inemaimg for embutido num produto comercial sem acordo com a BFL,
> remova-os do `REGISTRY` em `server.py` antes do deploy.

## Qualidade e inference steps

Cada modelo tem um **ponto Ã³timo de steps** â€” alÃ©m dele, vocÃª gasta
tempo sem ganho visÃ­vel. Detalhes completos em
[`docs/comparativo-modelos.md`](./docs/comparativo-modelos.md).

| Modelo | Steps recomendado | Mais steps ajuda? | Qualidade relativa |
|---|---:|---|---|
| `flux2-dev` | **28** | Sim, atÃ© ~28 â€” marginal depois | Topo absoluto (32B) |
| `qwen-edit-2511` | **40** | Sim, atÃ© ~40 â€” platÃ´ depois | Muito boa (foco em ediÃ§Ã£o/fidelidade) |
| `flux2-klein` | **4** | **NÃƒO** â€” piora acima de 4 (step-distilled) | Boa (~85% do dev) |
| `ernie` | **50** | Sim, atÃ© ~50 â€” platÃ´ depois | Competente (8B) |

**Fluxo recomendado:**

```
iteraÃ§Ã£o de prompt  â†’  flux2-klein (512Â², 4 steps)         â†’  segundos
validaÃ§Ã£o visual    â†’  flux2-klein (1024Â², 4 steps)        â†’  ~1 min
render final        â†’  flux2-dev (1024Â², 28 steps)         â†’  ~3 min
ediÃ§Ã£o com produto  â†’  qwen-edit-2511 + ref images         â†’  ~4 min
produÃ§Ã£o comercial  â†’  qwen-edit-2511 ou ernie (licenÃ§a OK)
```

## Consumindo de um cliente Node (timesmkt3)

O inemaimg foi desenhado pra ser consumido como uma API HTTP qualquer. No
timesmkt3 (`~/projetos/timesmkt3`) ele jÃ¡ estÃ¡ wireado como um "provider"
no mesmo padrÃ£o dos outros (kie, pollinations, piramyd), com drop-in zero
nos call-sites da pipeline.

### Arquivos tocados no timesmkt3

- `pipeline/generate-image-inemaimg.js` â€” provider novo. Exporta
  `generateImage(outputPath, prompt, model, aspectRatio)`, `AVAILABLE_MODELS`,
  `DEFAULT_MODEL`, `BASE_URL` e `getHealth`. Modo CLI incluso.
- `pipeline/worker.js` â€” adicionados o `require('./generate-image-inemaimg')`
  e a branch `if (p === 'inemaimg') return inemaimgProvider;` dentro de
  `getImageProvider()`.

Qualquer mÃ³dulo da pipeline que use o dispatcher
(`worker.js`, `worker-video.js`, `worker-ad-creative.js`, `worker-video-pro.js`)
passa a falar com o inemaimg automaticamente quando a env abaixo estiver
setada â€” zero mudanÃ§a nos call-sites.

### VariÃ¡veis de ambiente (no `.env` do timesmkt3)

```bash
IMAGE_PROVIDER=inemaimg                   # ativa o dispatcher
INEMAIMG_URL=http://localhost:8000        # ou http://<ip-do-servidor>:8000
INEMAIMG_MODEL=flux2-klein                # default; tambÃ©m: qwen-edit-2511, ernie, flux2-dev
INEMAIMG_QUALITY=fast                     # fast (padrÃ£o) | high
# INEMAIMG_TIMEOUT_S=1800                 # opcional; 30 min cobre cold starts
```

### Perfis `fast` vs `high`

| Modelo | `fast` | `high` |
|---|---|---|
| `flux2-klein` | 4 steps, 512Â² | 4 steps, 1024Â² |
| `qwen-edit-2511` | 15 steps, 512Â² | 40 steps, 1024Â² |
| `ernie` | 20 steps, 512Â² | 50 steps, 1024Â² |
| `flux2-dev` | 10 steps, 512Â² | 28 steps, 1024Â² |

`fast` Ã© pra iterar rÃ¡pido durante dev; `high` Ã© pra renders finais. Trocar
o perfil Ã© sÃ³ mudar a env â€” nÃ£o requer rebuild nem restart do timesmkt3.

### Smoke test direto pela CLI (antes de rodar a pipeline)

```bash
cd ~/projetos/timesmkt3
node pipeline/generate-image-inemaimg.js /tmp/teste.png "prompt aqui" flux2-klein 1:1
```

O CLI bate primeiro no `/health` pra te dar um status (modelo carregado,
`prewarm_status`, VRAM) e sÃ³ entÃ£o dispara `/generate`. Se o `flux2-klein`
ainda nÃ£o terminou de baixar, passa `qwen-edit-2511` no lugar â€” ele Ã© o
modelo prÃ©-aquecido pelo `INEMAIMG_PREWARM` do `docker-compose.yml`.

### Modelos gated

`flux2-klein` e `flux2-dev` sÃ£o gated no HF. O token tem que estar
disponÃ­vel **no container do inemaimg** (nÃ£o no timesmkt3 â€” o timesmkt3 sÃ³
fala HTTP com o inemaimg, nÃ£o baixa pesos). Ver a seÃ§Ã£o abaixo sobre
`HF_TOKEN`.

### IntegraÃ§Ã£o programÃ¡tica (fora do CLI)

```js
const inemaimg = require('./pipeline/generate-image-inemaimg');

// Health check antes de um batch pesado
const health = await inemaimg.getHealth();
if (health.prewarm_status !== 'ready') {
  // modelo ainda carregando â€” esperar ou cair num fallback
}

// Uma geraÃ§Ã£o
await inemaimg.generateImage(
  '/path/out.png',
  'a cyberpunk cat in a neon alley',
  'flux2-klein',
  '16:9',
);
```

## Acesso a modelos gated (FLUX.2)

Os modelos FLUX.2 exigem aprovaÃ§Ã£o no HuggingFace antes de baixar:

1. Logue em https://huggingface.co/ e visite:
   - https://huggingface.co/black-forest-labs/FLUX.2-klein-9B
   - https://huggingface.co/diffusers/FLUX.2-dev-bnb-4bit
   - (ERNIE e Qwen-Edit sÃ£o abertos, nÃ£o precisam de aprovaÃ§Ã£o)

2. Clique em **"Request access"** em cada pÃ¡gina. AprovaÃ§Ã£o para uso nÃ£o
   comercial costuma ser instantÃ¢nea.

3. Gere um token *read-only* em
   https://huggingface.co/settings/tokens e exporte antes de subir:
   ```bash
   export HF_TOKEN=hf_xxx
   docker compose up -d --build
   ```
   O `docker-compose.yml` jÃ¡ repassa `HF_TOKEN` pro container. Se a variÃ¡vel
   nÃ£o estiver no ambiente, sÃ³ os modelos pÃºblicos carregam â€” os gated
   retornam HTTP 403 com instruÃ§Ã£o no `detail`.

## Estrutura do cÃ³digo

```
inemaimg/
â”œâ”€â”€ server.py              # FastAPI + registry + lock serializado
â”œâ”€â”€ loaders/
â”‚   â”œâ”€â”€ __init__.py
â”‚   â”œâ”€â”€ _blackwell_shims.py  # workaround sm_120 (ver abaixo)
â”‚   â”œâ”€â”€ qwen_edit.py
â”‚   â”œâ”€â”€ ernie.py
â”‚   â”œâ”€â”€ flux2_klein.py
â”‚   â””â”€â”€ flux2_dev.py
â”œâ”€â”€ web/index.html         # playground (vanilla JS, servido em /)
â”œâ”€â”€ docker-compose.yml
â”œâ”€â”€ Dockerfile             # base nvcr.io/nvidia/pytorch:26.03-py3 arm64-sbsa
â””â”€â”€ requirements.txt
```

Cada loader expÃµe `load()` e `generate(pipe, req, images)`. Pra adicionar um
modelo novo, solte um arquivo em `loaders/` e registre a classe em
`REGISTRY` no `server.py`.

## ConcorrÃªncia

Uma Ãºnica `asyncio.Lock` serializa todo acesso Ã  GPU. Isso garante que a
gente nunca roda duas geraÃ§Ãµes ao mesmo tempo (OOM seguro) e serializa
trocas de modelo. `pipe()` e `_load()` rodam em `run_in_executor` pra nÃ£o
travar o event loop â€” `/health` continua respondendo durante uma geraÃ§Ã£o
longa.

## Quirks da plataforma (Blackwell / GB10 / sm_120)

### Shim de `nvrtc` (`loaders/_blackwell_shims.py`)

Alguns kernels do PyTorch sÃ£o JIT-compilados via `nvrtc` no primeiro uso.
No NGC 25.03 isso explodia com `"nvrtc: error: invalid value for
--gpu-architecture (-arch)"` pra `Tensor.prod()` e `Tensor.cumprod()` em
tensores CUDA especÃ­ficos â€” a thrash clÃ¡ssica Ã© o `image_grid_thw.prod(-1)`
dentro do encoder Qwen2.5-VL.

O shim em `_blackwell_shims.py` faz um monkey-patch minÃºsculo que roteia
prod/cumprod de tensores **int-CUDA** e **float-CUDA pequenos** (â‰¤ 1024
elementos) via CPU. Grandes reduÃ§Ãµes float continuam na GPU.

Remover este arquivo quando a base image tiver kernels nativos pra todos
os caminhos (teste: tirar, rodar uma geraÃ§Ã£o com imagem de referÃªncia; se
funcionar e nÃ£o degradar perf, foi). DependÃªncia jÃ¡ mÃ­nima â€” foi movida
prum arquivo separado justamente pra remover fÃ¡cil.

### Base image bumpada

`Dockerfile` usa `nvcr.io/nvidia/pytorch:26.03-py3`. O `25.03` rodava mas
uma geraÃ§Ã£o Qwen-Edit de 4 steps demorava **~290s steady-state** porque
vÃ¡rios paths de atenÃ§Ã£o caÃ­am em implementaÃ§Ãµes de referÃªncia. No `26.03`
(PyTorch 2.11) a mesma geraÃ§Ã£o cai pra ~31s. Sem offload CPU (GB10 tem
memÃ³ria unificada â€” offload Ã© contraproducente aqui).

## DÃ©bito tÃ©cnico conhecido

- **Porta exposta em `0.0.0.0` sem auth.** TemporÃ¡rio, pra permitir testes
  a partir de outras mÃ¡quinas da LAN. Antes de produÃ§Ã£o: reverter pra
  `127.0.0.1:8000:8000` ou adicionar middleware de API key.
- **Perf ainda abaixo do ideal teÃ³rico.** 4 steps em ~31s Ã© ~9x melhor que
  antes, mas o hardware provavelmente aguenta ~8s. Investigar com
  `torch.profiler` se o uso real pedir.

## Troubleshooting

### "Unexpected token 'I'" no UI
Significa que o backend devolveu um HTML "Internal Server Error" em vez
de JSON â€” alguma exception escapou dos handlers. Ver `docker compose logs
inemaimg` pra a traceback real.

### "model X is gated on HuggingFace"
Falta `HF_TOKEN` no ambiente ou o usuÃ¡rio do token nÃ£o tem acesso ao repo.
Ver seÃ§Ã£o *Acesso a modelos gated* acima.

### `prewarm_status: "failed"`
Olhar `prewarm_error` no `/health` e `docker compose logs inemaimg`.
Causas comuns: sem espaÃ§o em disco pro cache HF, sem token pra um modelo
gated, `INEMAIMG_PREWARM` apontando pra um id fora do registry.

### GeraÃ§Ã£o trava e GPU fica em 96% sem retornar
Aconteceu no NGC 25.03. O fix foi bumpar a base image â€” se reaparecer no
26.03, Ã© regressÃ£o nova e provavelmente outro op caindo em fallback sm_120.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>