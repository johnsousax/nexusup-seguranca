<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/nexusup-horizontal-negativo.svg">
  <img src="docs/brand/nexusup-horizontal-cor.svg" alt="NexusUp" width="300">
</picture>

# NexusUp Segurança

**Pentest autônomo com rastro de provas — a plataforma de análise de segurança da NexusUp.**

Segurança ofensiva multiagente, self-hosted. Um planejador explora, executores rodam
ferramentas de verdade, e todo achado fica amarrado aos ativos e ao tráfego HTTP que o provam.

Português (BR) · English · Türkçe · 简体中文 — a interface abre em **Português por padrão**.

</div>

---

## ⚠️ Uso autorizado apenas

Esta é uma ferramenta **ofensiva de verdade**. Ela encontra e explora falhas em sistemas reais.

- **Só rode contra sistemas que você tem autorização por escrito para testar.** Testar o
  sistema de terceiros sem autorização é crime (no Brasil, art. 154-A do Código Penal, Lei
  Carolina Dieckmann; e leis equivalentes em outros países).
- Antes de cada trabalho, preencha e colha a assinatura do cliente no modelo
  [`modelos/autorizacao-pentest.md`](modelos/autorizacao-pentest.md). Sem esse documento
  assinado, **não comece**. Ele define o escopo (o que pode e o que não pode ser tocado),
  a janela de tempo e os contatos de emergência.
- Para treinar e demonstrar, use laboratórios feitos para isso: DVWA, OWASP Juice Shop,
  HackTheBox, TryHackMe, ou máquinas suas.

A NexusUp fornece esta plataforma para consultoria de segurança **contratada e autorizada**.
O que você faz com ela é sua responsabilidade.

---

## O que é

A NexusUp Segurança recebe um alvo autorizado e conduz sozinha um teste de intrusão de ponta
a ponta: reconhecimento → identificação de superfícies → exploração com ferramentas reais →
relatório de vulnerabilidades **com evidência**. Cada achado nasce ligado ao ativo e à
captura de tráfego HTTP que o comprovam, então o relatório final não tem "achismo".

Por baixo há um **sistema multiagente com LLM**: um *planejador* decide o que investigar,
*executores* rodam as ferramentas (scanners, fuzzers, o proxy de captura), e um *duplo grafo*
(de ativos e de exploração) guarda o que foi descoberto e como uma coisa levou à outra.

## De onde veio (e a licença)

Esta plataforma é um **trabalho derivado** de projetos de código aberto, montado pela NexusUp
reunindo o melhor de três fontes:

- **[Autumn-27/ARTEX](https://github.com/Autumn-27)** — o projeto original (upstream), em chinês.
- **BaaRai/ARTEX** — fork de engenharia (base deste repositório): a versão mais nova e completa,
  com captura de tráfego, import/export de HAR, escopo com wildcard, reforço de segurança
  (`hardening/`), extensão de navegador e mais.
- **jiwoochris/artex-global** — fork de localização e defesa: de onde vêm o pacote `detections/`
  (assinaturas Sigma/Suricata para *detectar* esse tipo de ataque) e o `selfupdate/`.

Adições da NexusUp: tradução 100% em **Português (BR)**, identidade NexusUp, o modelo de
autorização de pentest e a skill de operação.

**Licença: GNU AGPL-3.0** (herdada do upstream). Este repositório continua AGPL-3.0 — veja
[`LICENSE`](LICENSE) e os créditos em [`NOTICE`](NOTICE). Se um dia você oferecer esta
plataforma como serviço acessível pela rede a terceiros, a AGPL §13 obriga a disponibilizar o
código-fonte a esses usuários. Rodá-la internamente para prestar consultoria **não** dispara
essa obrigação.

## Começar rápido

Pré-requisitos: Go 1.22+, Node 20+ e PostgreSQL (há um Postgres portátil documentado na sua
instalação em `~/ARTEX`).

```bash
# 1. Banco de dados em pé (veja scripts/ e docker-compose.yml)
# 2. Compilar e subir
./build.sh
./start.sh
# 3. Abrir o console
#    http://localhost:8787  — o token de setup aparece no log (procure "Setup token")
```

Interface em desenvolvimento, com PT-BR via proxy (sem recompilar o binário):

```bash
cd web && AUTOPENTEST_API=http://localhost:8787 npm install && npm run dev
# http://localhost:3000
```

Guia completo de instalação e configuração: [`docs/README.upstream.md`](docs/README.upstream.md).

## Como funciona (resumo)

| Peça | Papel |
|---|---|
| `agent/` | planejador + executores LLM (o cérebro) |
| `intercept/`, `traffic/` | proxy MITM de captura; import/export de HAR |
| `enrich/` | enriquecimento de ativos e achados |
| `detections/` | assinaturas Sigma/Suricata — o lado **defensivo** (detectar o ataque) |
| `report/` | geração de relatório com evidência |
| `hardening/` | reforço de segurança da própria plataforma |
| `web/` | console (Next.js), PT-BR embutido |
| `extension/` | extensão de navegador para captura |
| `selfupdate/` | atualização a partir de um canal de releases (precisa apontar para o seu) |

## Fluxo de um trabalho (os 30 mil bem feitos)

1. Fechar o escopo e colher a assinatura: [`modelos/autorizacao-pentest.md`](modelos/autorizacao-pentest.md).
2. Cadastrar a empresa e o escopo no console (só os alvos autorizados).
3. Rodar o teste autônomo e acompanhar o grafo de exploração.
4. Revisar os achados (cada um com sua evidência) e gerar o relatório.
5. Entregar o relatório ao cliente e acompanhar a correção.

---

## 📄 Documentos do sistema

- [NexusUp — Sistema Completo de Cibersegurança](NexusUp-Sistema-Completo.pdf) — o que cada sistema faz e como se conectam (uma frente só).
- [NexusUp Reversa (REA) — Sistema](NexusUp-Reversa-Sistema.pdf) — tudo que a engenharia reversa faz e como se liga ao ARTEX.

<div align="center">
<sub>NexusUp Segurança · derivado de ARTEX (AGPL-3.0) · uso autorizado apenas</sub>
</div>
