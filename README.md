ï»¿# ARCKHÉimg

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


> Servidor local multi-modelo de **geraêÂ§êÂ£o e ediêÂ§êÂ£o de imagens** com
> hot-swap entre Qwen-Edit, FLUX.2 e ERNIE, exposto como API HTTP e
> playground web. Roda em Docker no DGX Spark (GB10), consumido pelo
> [timesmkt3](https://github.com/linnoff88-dev/timesmkt3) como drop-in de
> provider de imagens.

![status](https://img.shields.io/badge/status-MVP-ff9f43) ![licenêÂ§a](https://img.shields.io/badge/licen%C3%A7a-projeto_interno-lightgrey) ![pytorch](https://img.shields.io/badge/pytorch-2.11%20(NGC%2026.03)-ee4c2c) ![gpu](https://img.shields.io/badge/gpu-Blackwell%20GB10-76b900)

## Sobre o projeto

O **ARCKHÉimg** nasceu de uma necessidade concreta do timesmkt3: têÂ­nhamos
que gerar centenas de imagens por semana pra campanhas de marketing,
pagando por chamadas em APIs como Kie.ai, Pollinations e OpenAI ê¢â¬â
cada uma com licenêÂ§as, preêÂ§os e limites de rate diferentes. Com a
chegada do **DGX Spark (GB10 Grace-Blackwell Superchip)** com 119 GB
de memêÂ³ria unificada, ficou inviêÂ¡vel *nêÂ£o* rodar tudo local.

O servidor resolve trêÂªs problemas de uma vez:

1. **Multi-modelo sob demanda** ê¢â¬â uma mesma API expêÂµe 4 modelos de
   imagem com perfis complementares (velocidade, qualidade, licenêÂ§a
   comercial) e troca entre eles em memêÂ³ria conforme a requisiêÂ§êÂ£o.
2. **Licenciamento claro** ê¢â¬â Qwen-Edit-2511 (Apache 2.0) e ERNIE
   (aberta) pra uso comercial; FLUX.2-klein e FLUX.2-dev (non-commercial)
   pra iteraêÂ§êÂ£o rêÂ¡pida e render premium durante o dev.
3. **Drop-in pra o timesmkt3** ê¢â¬â um `generateImage(outputPath, prompt,
   model, aspect)` que substitui qualquer outro provider sem mexer
   nos call-sites.

**Stack:** Python 3.12 + FastAPI + diffusers (git main) + PyTorch 2.11
(NGC `26.03-py3` arm64-sbsa) + Docker Compose.

**Arquitetura resumida:**

```
   timesmkt3 / curl / browser
            ê¢ââ
            ê¢âÂ¼
  ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
  ê¢ââ  FastAPI gateway  ê¢ââ  ê¢â â /health /models /generate
  ê¢ââ  asyncio.Lock GPU ê¢ââ
  ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
            ê¢ââ  (hot swap quando o modelo pedido != carregado)
            ê¢âÂ¼
  ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
  ê¢ââ  Model Registry   ê¢ââ
  ê¢ââ  qwen-edit-2511   ê¢ââ  ê¢â Â Apache 2.0, motor principal (prewarm)
  ê¢ââ  flux2-klein      ê¢ââ  ê¢â Â non-commercial, 4 steps, o mais rêÂ¡pido
  ê¢ââ  ernie            ê¢ââ  ê¢â Â aberta, T2I puro
  ê¢ââ  flux2-dev        ê¢ââ  ê¢â Â non-commercial, 4-bit, premium
  ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
            ê¢âÂ¼
  ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
  ê¢ââ  NVIDIA GB10      ê¢ââ  119 GB memêÂ³ria unificada, sm_120
  ê¢ââ  1 modelo quente  ê¢ââ  (registry êÂ© trivialmente extensêÂ­vel
  ê¢ââ                   ê¢ââ   pra multi-hot no futuro)
  ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
```

Mais contexto:
- VisêÂ£o, decisêÂµes de arquitetura, roadmap ê¢â â [`PROJETO.md`](./PROJETO.md)
- ComparaêÂ§êÂ£o têÂ©cnica dos modelos, VRAM, licenêÂ§as ê¢â â [`MODELOS.md`](./MODELOS.md)
- HistêÂ³rico de integraêÂ§êÂ£o com o timesmkt3 ê¢â â [`timesmkt3.md`](./timesmkt3.md)
- Guia de prompting + parêÂ¢metros do FLUX.2-klein ê¢â â [`docs/flux2-klein.md`](./docs/flux2-klein.md)
- Adaptar o MESMO prompt por provedor/modelo (locais medidos; nuvem marcada como nêÂ£o verificada) ê¢â â [`docs/prompt-por-provedor.md`](./docs/prompt-por-provedor.md)
- Comparativo de qualidade, steps e fluxo recomendado ê¢â â [`docs/comparativo-modelos.md`](./docs/comparativo-modelos.md)

## InstalaêÂ§êÂ£o

### 1. Requisitos de hardware e sistema

| Item | Alvo deste projeto | MêÂ­nimo pra rodar |
|---|---|---|
| GPU | NVIDIA GB10 (Blackwell, sm_120) | qualquer GPU com ê¢â°Â¥ 24 GB VRAM |
| Arquitetura | arm64-sbsa (NGC 26.03 tem build oficial) | x86_64 tambêÂ©m funciona, mas precisa swapar a base image pro build amd64 correspondente |
| RAM | 119 GB unificada (GB10) | 32 GB + 24 GB VRAM discreta |
| Disco | ~100 GB livres em `~/.cache/huggingface` | ~50 GB mêÂ­nimo (sêÂ³ Qwen-Edit + FLUX.2-klein) |
| Driver NVIDIA | 580.x+ (CUDA 13) | 550.x+ (CUDA 12.4) |
| Docker | Compose v2 + NVIDIA Container Toolkit ou CDI | idem |
| SO | Linux (testado em Ubuntu 24.04 kernel 6.14 NVIDIA) | qualquer Linux com suporte ao nvidia runtime |

> **Nota sobre Blackwell / sm_120:** o PyTorch 2.7 do NGC `25.03-py3`
> tinha kernels ausentes pra vêÂ¡rias operaêÂ§êÂµes em sm_120 e caêÂ­a em
> fallbacks lentos (uma geraêÂ§êÂ£o de 4 steps demorava ~290s). O bump
> pro NGC `26.03-py3` (PyTorch 2.11) resolveu isso ê¢â¬â mesma geraêÂ§êÂ£o
> agora roda em ~31s. Se vocêÂª for reimplantar noutra base image,
> valide com um smoke test antes e leia `loaders/_blackwell_shims.py`
> pra entender o workaround do `nvrtc` que ainda estêÂ¡ ativo.

### 2. PrêÂ©-requisitos no host

```bash
# Verificar GPU + driver
nvidia-smi

# Verificar Docker com acesso a GPU (NVIDIA Container Toolkit)
docker run --rm --gpus all nvcr.io/nvidia/pytorch:26.03-py3 nvidia-smi
# Se esse comando retornar um nvidia-smi vêÂ¡lido, a stack do host estêÂ¡ OK.

# Verificar espaêÂ§o livre pro cache de modelos
df -h ~/.cache/huggingface || df -h $HOME
```

Se o segundo comando falhar com erro de runtime, instale o
[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
antes de continuar.

### 3. Clonar e entrar no diretêÂ³rio

```bash
git clone git@github.com:linnoff88-dev/ARCKHÉimg.git
cd ARCKHÉimg
```

Estrutura que vocêÂª vai ver:

```
ARCKHÉimg/
ê¢âÅê¢ââ¬ê¢ââ¬ server.py                  # FastAPI + registry + asyncio lock
ê¢âÅê¢ââ¬ê¢ââ¬ loaders/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ _blackwell_shims.py    # workaround de nvrtc pra sm_120
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ qwen_edit.py           # motor principal (Apache 2.0)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ ernie.py               # text-to-image aberto
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ flux2_klein.py         # T2I + edit, 4 steps (non-commercial)
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ flux2_dev.py           # T2I premium 4-bit (non-commercial)
ê¢âÅê¢ââ¬ê¢ââ¬ web/index.html             # playground servido em /
ê¢âÅê¢ââ¬ê¢ââ¬ Dockerfile                 # base NGC 26.03-py3 arm64-sbsa
ê¢âÅê¢ââ¬ê¢ââ¬ docker-compose.yml
ê¢âÅê¢ââ¬ê¢ââ¬ requirements.txt
ê¢âÅê¢ââ¬ê¢ââ¬ PROJETO.md  MODELOS.md  timesmkt3.md  README.md
```

### 4. Autenticar no HuggingFace (obrigatêÂ³rio pros modelos gated)

FLUX.2-klein e FLUX.2-dev sêÂ£o gated ê¢â¬â exigem aprovaêÂ§êÂ£o na pêÂ¡gina do
modelo **e** um token HF exportado pro container. Ver a seêÂ§êÂ£o
[Acesso a modelos gated (FLUX.2)](#acesso-a-modelos-gated-flux2) abaixo
pro passo-a-passo completo. Se vocêÂª sêÂ³ vai usar `qwen-edit-2511` ou
`ernie`, **pule essa etapa**: eles sêÂ£o pêÂºblicos.

Jeito rêÂ¡pido, assumindo que vocêÂª jêÂ¡ aprovou os gates e jêÂ¡ rodou
`huggingface-cli login` no host:

```bash
export HF_TOKEN=$(cat ~/.cache/huggingface/token)
```

O `docker-compose.yml` jêÂ¡ faz `HF_TOKEN=${HF_TOKEN:-}`, entêÂ£o qualquer
valor exportado no shell êÂ© passado pro container. Se a variêÂ¡vel nêÂ£o
estiver setada, sêÂ³ os modelos pêÂºblicos carregam.

### 5. Primeiro boot (build + download dos pesos)

```bash
docker compose up -d --build
docker compose logs -f
```

O que acontece internamente:

1. **Build da imagem** (~10 min na primeira vez, 2ê¢â¬â3 min nas seguintes).
   A base NGC `26.03-py3` arm64-sbsa tem ~20 GB ê¢â¬â o pull ocupa mais
   tempo que o build em si.
2. **Prewarm assêÂ­ncrono do Qwen-Edit-2511** (`ARCKHÉIMG_PREWARM=qwen-edit-2511`
   no compose). Na primeira subida, baixa **~40 GB de pesos** via
   hf_transfer. Em uma conexêÂ£o têÂ­pica residencial isso leva **~10ê¢â¬â20 min**;
   em fibra empresarial, ~5 min. Os modelos ficam cacheados em
   `~/.cache/huggingface` (volume montado), entêÂ£o boots seguintes nêÂ£o
   re-baixam nada ê¢â¬â sêÂ³ carregam pra VRAM em ~4 min.
3. **`/health` responde imediatamente** mesmo durante o download ê¢â¬â o
   prewarm roda em task separada. VocêÂª pode pollar o campo
   `prewarm_status` atêÂ© ele virar `ready`:

```bash
# Em outro terminal enquanto o boot acontece:
watch -n 2 'curl -s localhost:8000/health | python3 -m json.tool'
```

Estados possêÂ­veis do `prewarm_status`:
- `running` ê¢â â download ou load em andamento, esperar
- `ready` ê¢â â primeira geraêÂ§êÂ£o vai rodar na hora
- `failed` ê¢â â olhar `prewarm_error` no JSON e `docker compose logs ARCKHÉimg`

### 6. Verificar que estêÂ¡ tudo funcionando

```bash
# 1. Health check
curl -s localhost:8000/health | python3 -m json.tool
# Deve retornar prewarm_status: ready e gpu_memory_allocated_gb > 0

# 2. Listar modelos
curl -s localhost:8000/models | python3 -m json.tool

# 3. Playground no browser
#    Abra: http://localhost:8000/  (ou o IP do host na LAN)
```

Na UI vocêÂª vai ver:
- Badge verde "pronto ê¢â¬â qwen-edit-2511 êÂ· 53.79 GB" no canto superior direito
- Select com os 4 modelos disponêÂ­veis
- Controles de prompt, tamanho, steps, cfg, seed
- HistêÂ³rico persistente das suas geraêÂ§êÂµes

### 7. Smoke test real (opcional mas recomendado)

Dispara uma geraêÂ§êÂ£o simples de 4 steps no Qwen-Edit pra confirmar que
a GPU têÂ¡ processando de verdade:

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
    with open("/tmp/ARCKHÉimg_smoke.png", "wb") as f:
        f.write(base64.b64decode(j["image"]))
print("saved /tmp/ARCKHÉimg_smoke.png")
PY
```

Tempos esperados no GB10:
- **4 steps em 384êÂ²**: ~30s (primeira vez, ~31s; subsequentes, ~25s)
- **40 steps em 1024êÂ²** (recomendado do Qwen): ~3ê¢â¬â4 min
- **4 steps em 512êÂ²** no FLUX.2-klein: alguns segundos (depois que
  terminar de baixar os ~35 GB do klein)

### 8. Parar, reiniciar, troubleshoot

```bash
# Parar
docker compose down

# Reiniciar preservando o cache HF
docker compose restart

# Rebuild da imagem (necessêÂ¡rio sêÂ³ quando mexe em server.py, loaders/,
# Dockerfile ou requirements.txt ê¢â¬â arquivos em web/ sêÂ£o volume mount
# e atualizam na hora)
docker compose up -d --build

# Logs ao vivo
docker compose logs -f

# Entrar no container pra debugar
docker compose exec ARCKHÉimg bash
```

Causas comuns de falha no boot:

| Sintoma | Causa provêÂ¡vel | Fix |
|---|---|---|
| `prewarm_status: failed` | `ARCKHÉIMG_PREWARM` aponta pra um id fora do registry | conferir `server.py:REGISTRY` e corrigir o compose |
| `403 Forbidden` no download | modelo gated sem `HF_TOKEN` | ver seêÂ§êÂ£o [Acesso a modelos gated](#acesso-a-modelos-gated-flux2) |
| `CUDA out of memory` | outro processo segurou a GPU | `nvidia-smi` ê¢â â matar processo; ou ajustar `USE_CPU_OFFLOAD=True` no loader |
| `nvrtc: invalid value for --gpu-architecture` | base image sem kernels pra sm_120 | **nêÂ£o deveria acontecer no 26.03**; se acontecer, o shim em `loaders/_blackwell_shims.py` jêÂ¡ cobre o caso conhecido ê¢â¬â abrir issue descrevendo a op que falhou |
| `/health` trava durante geraêÂ§êÂ£o | versêÂ£o antiga rodando `pipe()` no event loop | o fix jêÂ¡ estêÂ¡ no `main` (executor), puxar `git pull && docker compose up -d --build` |

## Subir o serviêÂ§o (quick reference)

```bash
# 1. (primeira vez) exportar token do HF pra repos gated
export HF_TOKEN=$(cat ~/.cache/huggingface/token)  # ou hf_xxx direto

# 2. subir
docker compose up -d --build

# 3. acompanhar logs enquanto o prewarm acontece
docker compose logs -f
```

O primeiro boot faz download dos pesos do modelo prêÂ©-aquecido (`qwen-edit-2511`,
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
`prewarm_status` êÂ© um de `idle | running | ready | failed`. O prewarm roda
assêÂ­ncrono ê¢â¬â o `/health` responde imediatamente no boot e vocêÂª pode pollar
essa chave atêÂ© virar `ready`.

### `GET /models`
Lista modelos disponêÂ­veis no registry e qual estêÂ¡ atualmente carregado.

### `POST /models/load`
PrêÂ©-carrega um modelo especêÂ­fico. êÅ¡til pra aquecer antes de uma rajada.
```json
{ "model": "flux2-klein" }
```

### `POST /generate`
Gera uma imagem. Troca o modelo em memêÂ³ria se necessêÂ¡rio (custa o swap).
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

| ID | Tipo | LicenêÂ§a | Notas |
|---|---|---|---|
| `qwen-edit-2511` | EdiêÂ§êÂ£o + multi-imagem | Apache 2.0 | Motor principal. Exige 1ê¢â¬â3 imagens de referêÂªncia. |
| `ernie` | Text-to-image puro | Aberta | Rejeita `images`. |
| `flux2-klein` | T2I + ediêÂ§êÂ£o, 4 steps | FLUX **Non-Commercial** | AtêÂ© 4 ref images. `guidance_scale` ignorado (fixo 1.0). Sem `negative_prompt`. [Guia completo](./docs/flux2-klein.md). |
| `flux2-dev` | T2I premium, 4-bit | FLUX **Non-Commercial** | Usa `diffusers/FLUX.2-dev-bnb-4bit`. Gated. |

> **Aviso de licenêÂ§a:** `flux2-klein` e `flux2-dev` sêÂ£o FLUX Non-Commercial.
> Se o ARCKHÉimg for embutido num produto comercial sem acordo com a BFL,
> remova-os do `REGISTRY` em `server.py` antes do deploy.

## Qualidade e inference steps

Cada modelo tem um **ponto êÂ³timo de steps** ê¢â¬â alêÂ©m dele, vocêÂª gasta
tempo sem ganho visêÂ­vel. Detalhes completos em
[`docs/comparativo-modelos.md`](./docs/comparativo-modelos.md).

| Modelo | Steps recomendado | Mais steps ajuda? | Qualidade relativa |
|---|---:|---|---|
| `flux2-dev` | **28** | Sim, atêÂ© ~28 ê¢â¬â marginal depois | Topo absoluto (32B) |
| `qwen-edit-2511` | **40** | Sim, atêÂ© ~40 ê¢â¬â platêÂ´ depois | Muito boa (foco em ediêÂ§êÂ£o/fidelidade) |
| `flux2-klein` | **4** | **NêÆO** ê¢â¬â piora acima de 4 (step-distilled) | Boa (~85% do dev) |
| `ernie` | **50** | Sim, atêÂ© ~50 ê¢â¬â platêÂ´ depois | Competente (8B) |

**Fluxo recomendado:**

```
iteraêÂ§êÂ£o de prompt  ê¢â â  flux2-klein (512êÂ², 4 steps)         ê¢â â  segundos
validaêÂ§êÂ£o visual    ê¢â â  flux2-klein (1024êÂ², 4 steps)        ê¢â â  ~1 min
render final        ê¢â â  flux2-dev (1024êÂ², 28 steps)         ê¢â â  ~3 min
ediêÂ§êÂ£o com produto  ê¢â â  qwen-edit-2511 + ref images         ê¢â â  ~4 min
produêÂ§êÂ£o comercial  ê¢â â  qwen-edit-2511 ou ernie (licenêÂ§a OK)
```

## Consumindo de um cliente Node (timesmkt3)

O ARCKHÉimg foi desenhado pra ser consumido como uma API HTTP qualquer. No
timesmkt3 (`~/projetos/timesmkt3`) ele jêÂ¡ estêÂ¡ wireado como um "provider"
no mesmo padrêÂ£o dos outros (kie, pollinations, piramyd), com drop-in zero
nos call-sites da pipeline.

### Arquivos tocados no timesmkt3

- `pipeline/generate-image-ARCKHÉimg.js` ê¢â¬â provider novo. Exporta
  `generateImage(outputPath, prompt, model, aspectRatio)`, `AVAILABLE_MODELS`,
  `DEFAULT_MODEL`, `BASE_URL` e `getHealth`. Modo CLI incluso.
- `pipeline/worker.js` ê¢â¬â adicionados o `require('./generate-image-ARCKHÉimg')`
  e a branch `if (p === 'ARCKHÉimg') return ARCKHÉimgProvider;` dentro de
  `getImageProvider()`.

Qualquer mêÂ³dulo da pipeline que use o dispatcher
(`worker.js`, `worker-video.js`, `worker-ad-creative.js`, `worker-video-pro.js`)
passa a falar com o ARCKHÉimg automaticamente quando a env abaixo estiver
setada ê¢â¬â zero mudanêÂ§a nos call-sites.

### VariêÂ¡veis de ambiente (no `.env` do timesmkt3)

```bash
IMAGE_PROVIDER=ARCKHÉimg                   # ativa o dispatcher
ARCKHÉIMG_URL=http://localhost:8000        # ou http://<ip-do-servidor>:8000
ARCKHÉIMG_MODEL=flux2-klein                # default; tambêÂ©m: qwen-edit-2511, ernie, flux2-dev
ARCKHÉIMG_QUALITY=fast                     # fast (padrêÂ£o) | high
# ARCKHÉIMG_TIMEOUT_S=1800                 # opcional; 30 min cobre cold starts
```

### Perfis `fast` vs `high`

| Modelo | `fast` | `high` |
|---|---|---|
| `flux2-klein` | 4 steps, 512êÂ² | 4 steps, 1024êÂ² |
| `qwen-edit-2511` | 15 steps, 512êÂ² | 40 steps, 1024êÂ² |
| `ernie` | 20 steps, 512êÂ² | 50 steps, 1024êÂ² |
| `flux2-dev` | 10 steps, 512êÂ² | 28 steps, 1024êÂ² |

`fast` êÂ© pra iterar rêÂ¡pido durante dev; `high` êÂ© pra renders finais. Trocar
o perfil êÂ© sêÂ³ mudar a env ê¢â¬â nêÂ£o requer rebuild nem restart do timesmkt3.

### Smoke test direto pela CLI (antes de rodar a pipeline)

```bash
cd ~/projetos/timesmkt3
node pipeline/generate-image-ARCKHÉimg.js /tmp/teste.png "prompt aqui" flux2-klein 1:1
```

O CLI bate primeiro no `/health` pra te dar um status (modelo carregado,
`prewarm_status`, VRAM) e sêÂ³ entêÂ£o dispara `/generate`. Se o `flux2-klein`
ainda nêÂ£o terminou de baixar, passa `qwen-edit-2511` no lugar ê¢â¬â ele êÂ© o
modelo prêÂ©-aquecido pelo `ARCKHÉIMG_PREWARM` do `docker-compose.yml`.

### Modelos gated

`flux2-klein` e `flux2-dev` sêÂ£o gated no HF. O token tem que estar
disponêÂ­vel **no container do ARCKHÉimg** (nêÂ£o no timesmkt3 ê¢â¬â o timesmkt3 sêÂ³
fala HTTP com o ARCKHÉimg, nêÂ£o baixa pesos). Ver a seêÂ§êÂ£o abaixo sobre
`HF_TOKEN`.

### IntegraêÂ§êÂ£o programêÂ¡tica (fora do CLI)

```js
const ARCKHÉimg = require('./pipeline/generate-image-ARCKHÉimg');

// Health check antes de um batch pesado
const health = await ARCKHÉimg.getHealth();
if (health.prewarm_status !== 'ready') {
  // modelo ainda carregando ê¢â¬â esperar ou cair num fallback
}

// Uma geraêÂ§êÂ£o
await ARCKHÉimg.generateImage(
  '/path/out.png',
  'a cyberpunk cat in a neon alley',
  'flux2-klein',
  '16:9',
);
```

## Acesso a modelos gated (FLUX.2)

Os modelos FLUX.2 exigem aprovaêÂ§êÂ£o no HuggingFace antes de baixar:

1. Logue em https://huggingface.co/ e visite:
   - https://huggingface.co/black-forest-labs/FLUX.2-klein-9B
   - https://huggingface.co/diffusers/FLUX.2-dev-bnb-4bit
   - (ERNIE e Qwen-Edit sêÂ£o abertos, nêÂ£o precisam de aprovaêÂ§êÂ£o)

2. Clique em **"Request access"** em cada pêÂ¡gina. AprovaêÂ§êÂ£o para uso nêÂ£o
   comercial costuma ser instantêÂ¢nea.

3. Gere um token *read-only* em
   https://huggingface.co/settings/tokens e exporte antes de subir:
   ```bash
   export HF_TOKEN=hf_xxx
   docker compose up -d --build
   ```
   O `docker-compose.yml` jêÂ¡ repassa `HF_TOKEN` pro container. Se a variêÂ¡vel
   nêÂ£o estiver no ambiente, sêÂ³ os modelos pêÂºblicos carregam ê¢â¬â os gated
   retornam HTTP 403 com instruêÂ§êÂ£o no `detail`.

## Estrutura do cêÂ³digo

```
ARCKHÉimg/
ê¢âÅê¢ââ¬ê¢ââ¬ server.py              # FastAPI + registry + lock serializado
ê¢âÅê¢ââ¬ê¢ââ¬ loaders/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ __init__.py
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ _blackwell_shims.py  # workaround sm_120 (ver abaixo)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ qwen_edit.py
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ ernie.py
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ flux2_klein.py
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ flux2_dev.py
ê¢âÅê¢ââ¬ê¢ââ¬ web/index.html         # playground (vanilla JS, servido em /)
ê¢âÅê¢ââ¬ê¢ââ¬ docker-compose.yml
ê¢âÅê¢ââ¬ê¢ââ¬ Dockerfile             # base nvcr.io/nvidia/pytorch:26.03-py3 arm64-sbsa
ê¢ââê¢ââ¬ê¢ââ¬ requirements.txt
```

Cada loader expêÂµe `load()` e `generate(pipe, req, images)`. Pra adicionar um
modelo novo, solte um arquivo em `loaders/` e registre a classe em
`REGISTRY` no `server.py`.

## ConcorrêÂªncia

Uma êÂºnica `asyncio.Lock` serializa todo acesso êÂ  GPU. Isso garante que a
gente nunca roda duas geraêÂ§êÂµes ao mesmo tempo (OOM seguro) e serializa
trocas de modelo. `pipe()` e `_load()` rodam em `run_in_executor` pra nêÂ£o
travar o event loop ê¢â¬â `/health` continua respondendo durante uma geraêÂ§êÂ£o
longa.

## Quirks da plataforma (Blackwell / GB10 / sm_120)

### Shim de `nvrtc` (`loaders/_blackwell_shims.py`)

Alguns kernels do PyTorch sêÂ£o JIT-compilados via `nvrtc` no primeiro uso.
No NGC 25.03 isso explodia com `"nvrtc: error: invalid value for
--gpu-architecture (-arch)"` pra `Tensor.prod()` e `Tensor.cumprod()` em
tensores CUDA especêÂ­ficos ê¢â¬â a thrash clêÂ¡ssica êÂ© o `image_grid_thw.prod(-1)`
dentro do encoder Qwen2.5-VL.

O shim em `_blackwell_shims.py` faz um monkey-patch minêÂºsculo que roteia
prod/cumprod de tensores **int-CUDA** e **float-CUDA pequenos** (ê¢â°Â¤ 1024
elementos) via CPU. Grandes reduêÂ§êÂµes float continuam na GPU.

Remover este arquivo quando a base image tiver kernels nativos pra todos
os caminhos (teste: tirar, rodar uma geraêÂ§êÂ£o com imagem de referêÂªncia; se
funcionar e nêÂ£o degradar perf, foi). DependêÂªncia jêÂ¡ mêÂ­nima ê¢â¬â foi movida
prum arquivo separado justamente pra remover fêÂ¡cil.

### Base image bumpada

`Dockerfile` usa `nvcr.io/nvidia/pytorch:26.03-py3`. O `25.03` rodava mas
uma geraêÂ§êÂ£o Qwen-Edit de 4 steps demorava **~290s steady-state** porque
vêÂ¡rios paths de atenêÂ§êÂ£o caêÂ­am em implementaêÂ§êÂµes de referêÂªncia. No `26.03`
(PyTorch 2.11) a mesma geraêÂ§êÂ£o cai pra ~31s. Sem offload CPU (GB10 tem
memêÂ³ria unificada ê¢â¬â offload êÂ© contraproducente aqui).

## DêÂ©bito têÂ©cnico conhecido

- **Porta exposta em `0.0.0.0` sem auth.** TemporêÂ¡rio, pra permitir testes
  a partir de outras mêÂ¡quinas da LAN. Antes de produêÂ§êÂ£o: reverter pra
  `127.0.0.1:8000:8000` ou adicionar middleware de API key.
- **Perf ainda abaixo do ideal teêÂ³rico.** 4 steps em ~31s êÂ© ~9x melhor que
  antes, mas o hardware provavelmente aguenta ~8s. Investigar com
  `torch.profiler` se o uso real pedir.

## Troubleshooting

### "Unexpected token 'I'" no UI
Significa que o backend devolveu um HTML "Internal Server Error" em vez
de JSON ê¢â¬â alguma exception escapou dos handlers. Ver `docker compose logs
ARCKHÉimg` pra a traceback real.

### "model X is gated on HuggingFace"
Falta `HF_TOKEN` no ambiente ou o usuêÂ¡rio do token nêÂ£o tem acesso ao repo.
Ver seêÂ§êÂ£o *Acesso a modelos gated* acima.

### `prewarm_status: "failed"`
Olhar `prewarm_error` no `/health` e `docker compose logs ARCKHÉimg`.
Causas comuns: sem espaêÂ§o em disco pro cache HF, sem token pra um modelo
gated, `ARCKHÉIMG_PREWARM` apontando pra um id fora do registry.

### GeraêÂ§êÂ£o trava e GPU fica em 96% sem retornar
Aconteceu no NGC 25.03. O fix foi bumpar a base image ê¢â¬â se reaparecer no
26.03, êÂ© regressêÂ£o nova e provavelmente outro op caindo em fallback sm_120.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>