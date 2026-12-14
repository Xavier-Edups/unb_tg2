# Avaliação Comparativa de Modelos de *Gaussian Splatting* em Hardware Limitado (3DGS vs. 3DGUT vs. 3DGRT)

Repositório oficial de códigos, *notebooks*, métricas consolidadas e renderizações da monografia de graduação em Ciência da Computação (**CIC/UnB**):

> **Título:** *Avaliação Comparativa de Modelos de Gaussian Splatting para Síntese de Novas Vistas em Hardware Limitado*
> **Autor:** Eduardo X. Dantas
> **Orientador:** Prof. Dr. Camilo Chang Dórea (CIC/UnB)

---

## Visão Geral

Este projeto realiza uma avaliação experimental padronizada e reprodutível entre três formulações de Síntese de Novas Vistas (*Novel View Synthesis*, NVS) baseadas em primitivas Gaussianas explícitas:

- **3DGS** (*3D Gaussian Splatting* — Inria, `gaussian-splatting`, *commit* `54c035f`): rasterização diferenciável com aproximação linear *EWA Splatting*.
- **3DGUT** (*3D Gaussian Unscented Transform* — NVIDIA, `3dgrut` v2.0.0): rasterização por ladrilhos com projeção não linear via pontos Sigma e avaliação 3D.
- **3DGRT** (*3D Gaussian Ray Tracing* — NVIDIA, `3dgrut` v2.0.0): *ray tracing* volumétrico acelerado por hardware (OptiX/BVH).

Todos os **21 treinamentos completos** (7 cenas × 3 modelos) e as respectivas avaliações de qualidade visual e desempenho de inferência foram conduzidos em ambiente de recursos restritos: **GPU NVIDIA Tesla T4 (16 GB de VRAM, arquitetura Turing, RT Cores de 1ª geração)** via Google Colaboratory.

---

## Estrutura do Repositório

```text
.
├── notebooks/
│   ├── gaussian_splatting.ipynb   # Treinamento (30k iter., --eval) e avaliação padronizada do 3DGS
│   └── 3dgrut.ipynb               # Treinamento (30k iter.) e avaliação padronizada de 3DGUT e 3DGRT
├── gs_graphs.ipynb                # Geração de todos os gráficos comparativos da monografia (PDF/PNG)
├── resultados/
│   ├── *.json                     # 21 arquivos JSON com métricas consolidadas (7 cenas × 3 modelos)
│   └── renders/                   # Imagens renderizadas nas vistas de teste (+ ground truth) de todas as cenas e modelos
└── README.md
```

---

## Ambiente Experimental

| Componente | Especificação |
| :--- | :--- |
| **Plataforma** | Google Colaboratory (perfil *High-RAM*) |
| **GPU** | NVIDIA Tesla T4 (Turing, 16 GB VRAM, RT Cores 1ª geração) |
| **Sistema Operacional** | Linux Ubuntu 24.04.5 LTS |
| **Software** | Python 3.10, PyTorch 2.6.0+cu124, CUDA Toolkit 12.4 |
| **Implementação 3DGS** | `graphdeco-inria/gaussian-splatting` (*commit* `54c035f`) |
| **Implementação 3DGUT / 3DGRT** | `nv-tlabs/3dgrut` (versão `2.0.0`) |
| **Dataset** | Mip-NeRF 360 — 7 cenas: 3 *outdoor* (*bicycle*, *garden*, *stump*) e 4 *indoor* (*bonsai*, *counter*, *kitchen*, *room*) |
| **Protocolo** | Subamostragem uniforme de **4×**, divisão treino/teste **7:1**, **30.000 iterações**, SH grau 3 |

---

## Como Reproduzir os Experimentos

### 1. Download do Conjunto de Dados (Mip-NeRF 360)

Faça o download das cenas do conjunto de dados **Mip-NeRF 360** (já calibradas via COLMAP):

- **Link do Dataset:** `http://storage.googleapis.com/gresearch/refraw360/360_v2.zip`

Extraia as pastas das cenas desejadas (`bicycle`, `garden`, `stump`, `bonsai`, `counter`, `kitchen`, `room`) no seu Google Drive ou diretamente no armazenamento da sessão do Google Colaboratory.

### 2. Treinamento e Avaliação no Google Colab

1. Abra o *notebook* correspondente no Google Colaboratory:
   - **Para 3DGS:** `notebooks/gaussian_splatting.ipynb`
   - **Para 3DGUT e 3DGRT:** `notebooks/3dgrut.ipynb`
2. No menu **Ambiente de execução → Alterar o tipo de ambiente de execução**, selecione **GPU T4** (preferencialmente com *High-RAM* ativado).
3. Ajuste o caminho da cena/dataset conforme o local onde os arquivos foram salvos.
4. **Execute as células sequencialmente** desde a instalação das dependências até a célula de treinamento (e, em seguida, as células de avaliação para gerar o `.json` de métricas e salvar as renderizações de teste).

> **Nota de reprodutibilidade:** o *notebook* do 3DGS ativa explicitamente a opção `--eval` para assegurar a mesma partição treino/teste `7:1` adotada nativamente pelo `3dgrut`. Em todos os modelos, a avaliação realiza *warm-up* na GPU, cronometra a inferência isoladamente via eventos CUDA e computa PSNR, SSIM, LPIPS (rede VGG) e variantes com correção cromática afim (CC-*).

### 3. Regeneração dos Gráficos da Monografia

Para reproduzir todos os gráficos do Capítulo 4 (em formato `.pdf` vetorial e `.png` a 300 DPI), abra e execute sequencialmente todas as células de:

- `gs_graphs.ipynb`

---

## Resumo dos Resultados Consolidados (Médias Globais — 7 Cenas, 4×)

| Modelo | PSNR (dB) ↑ | SSIM ↑ | LPIPS (VGG) ↓ | Tempo Total (7 cenas) ↓ | Pico Médio VRAM ↓ | Inferência Média ↑ | Gaussianas (M) ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **3DGS (Inria)** | **29,43** | **0,8825** | **0,1673** | 8h37m | 7,26 GB | **42,09 FPS** (59,51 *indoor*) | **2,59 M** |
| **3DGUT (NVIDIA)** | 29,24 | 0,8794 | 0,1700 | **8h16m** | **6,21 GB** | 32,75 FPS (46,49 *indoor*) | 2,99 M |
| **3DGRT (NVIDIA)** | 28,54 | 0,8717 | 0,1754 | 24h28m | 6,99 GB (pico 13,9 GB) | 11,12 FPS (14,76 *indoor*) | 3,42 M |

Os valores detalhados por cena (incluindo métricas CC-*, desvio-padrão temporal e tamanho em disco) estão disponíveis nos 21 arquivos em `resultados/*.json`, e as amostras visuais correspondentes encontram-se em `resultados/renders/`.

---

## Referências Principais

- **Mip-NeRF 360:** Barron, J. T. et al. *Mip-NeRF 360: Unbounded Anti-Aliased Neural Radiance Fields*. CVPR, 2022.
- **3DGS:** Kerbl, B. et al. *3D Gaussian Splatting for Real-Time Radiance Field Rendering*. ACM Transactions on Graphics (SIGGRAPH), 2023.
- **3DGRT:** Moenne-Loccoz, N. et al. *3D Gaussian Ray Tracing: Fast Tracing of Particle Scenes*. ACM Transactions on Graphics (SIGGRAPH Asia), 2024.
- **3DGUT:** Wu, Q. et al. *3DGUT: Enabling Distorted Cameras and Secondary Rays in Gaussian Splatting*. CVPR, 2025.
