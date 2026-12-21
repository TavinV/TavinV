# Otávio Vinícius

**Engenheiro de software full stack, com foco em backend**

[LinkedIn](https://linkedin.com/in/otavioviniciusflauzino) · [Flauzino Sistemas](https://flauzinosistemas.com.br/) · [Visage](https://visage.app.br/) · [Genus](https://github.com/TavinV/Genus) · [E&#8209;mail](mailto:otavioviniciusads@gmail.com)

Trabalho com sistemas financeiros em produção na Maquinacode e sou fundador da Flauzino Sistemas, onde desenvolvo produtos próprios de reconhecimento facial e gestão de RH. Atuo da definição da arquitetura à implementação e manutenção.

## Produtos

<br>

<p align="center">
  <a href="https://github.com/TavinV/Genus"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/genus-dark.svg"><img src="assets/genus-light.svg" width="250" alt="Genus"></picture></a>
</p>

<p align="center"><b>SaaS de gestão de RH com ponto eletrônico por reconhecimento facial</b></p>

<p align="center">Plataforma multiempresa para jornada de trabalho, com ponto REP-P, escalas, banco de horas, férias e fechamento do mês. Cada marcação recebe número sequencial e hash encadeado ao registro anterior.</p>

<p align="center">Vencedora do Startup Challenge UMC 2026<br><a href="https://github.com/TavinV/Genus">Ver repositório</a></p>

<br>

<p align="center">
  <a href="https://visage.app.br/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/visage-dark.svg"><img src="assets/visage-light.svg" width="250" alt="Visage"></picture></a>
</p>

<p align="center"><b>SaaS de reconhecimento facial para chamadas escolares</b></p>

<p align="center">Plataforma multiempresa que registra a presença dos alunos por identificação biométrica, com prova de vida, anti-spoofing e baixa latência. É a origem do motor facial usado na Genus.</p>

<p align="center"><a href="https://visage.app.br/">Acessar o site</a></p>

<br>

## Reconhecimento facial

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/reconhecimento-facial-dark.png">
  <img src="assets/reconhecimento-facial-light.png" width="46%" align="left" alt="Retrato de Otávio Vinícius em malha facial formada por caracteres">
</picture>

**Desenvolvo soluções de reconhecimento facial há mais de um ano**, da captura na câmera à decisão de identidade. Esse trabalho sustenta o Visage, na chamada escolar, e a Genus, no ponto eletrônico.

O motor detecta o rosto, verifica se há uma pessoa real diante da câmera e compara embeddings com InsightFace (SCRFD e ArcFace) e MiniFASNet, sobre ONNX Runtime.

No [benchmark da Genus](https://github.com/TavinV/Genus/blob/main/docs/benchmark.md), em uma VPS de 1 vCPU, identificar um rosto entre 240 candidatos levou 101 ms na mediana e 128 ms no p95, com rede e upload incluídos.

Biometria é dado pessoal sensível, e a LGPD orienta a arquitetura dos dois produtos: consentimento registrado antes do cadastro, embeddings cifrados com AES-256-GCM, decifrados apenas em memória, e uma chave de criptografia por empresa. No Visage, revogar o consentimento apaga a biometria.

<br clear="left">

## Experiência

**Maquinacode** · Desenvolvedor full stack<br>
Desenvolvimento e manutenção de sistemas financeiros em produção, do banco de dados à interface, com Node.js, Fastify, PostgreSQL e Next.js.

**Flauzino Sistemas** · Fundador<br>
Arquitetura e desenvolvimento de produtos de reconhecimento facial. Respondo pelas decisões técnicas do Visage e da Genus, do motor biométrico em Python às APIs, filas e aplicações web.

## Áreas de atuação

**Sistemas financeiros.** Backends transacionais com consistência garantida no banco: transações atômicas, controle de concorrência e integridade das operações.

**Arquitetura de backend.** APIs, serviços e workers com responsabilidades separadas, processamento assíncrono com filas e outbox, isolamento de dados entre empresas, escalabilidade e observabilidade.

**Segurança e LGPD.** Autenticação, controle de acesso por papéis, criptografia de dados biométricos e trilhas de auditoria.

**Engenharia de software.** Organização de código, testes automatizados, CI/CD, revisão e manutenção de sistemas em produção.

## Stack

**Back-end**<br>
<img src="assets/stack/go.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Go&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/nodejs.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Node.js&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/fastify.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Fastify&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/python.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Python&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/fastapi.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;FastAPI

**Front-end**<br>
<img src="assets/stack/typescript.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;TypeScript&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/react.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;React&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/nextjs.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Next.js&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/tailwindcss.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Tailwind&nbsp;CSS

**Dados e visão computacional**<br>
<img src="assets/stack/postgresql.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;PostgreSQL&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/redis.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Redis&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/mongodb.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;MongoDB&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/opencv.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;OpenCV&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/onnx.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;ONNX&nbsp;Runtime

**Infraestrutura e qualidade**<br>
<img src="assets/stack/docker.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Docker&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/nginx.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Nginx&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/githubactions.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;GitHub&nbsp;Actions&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/jest.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Jest&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/vitest.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Vitest&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/stack/postman.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Postman

## Formação

**Engenharia de Software** · UMC<br>
Cursando.

**Técnico em Desenvolvimento de Sistemas** · SENAI Nami Jafet<br>
Concluído em 2025, com nota máxima.

## Ferramentas de IA

<img src="assets/claude-code.svg" width="56" align="left" alt="Mascote do Claude Code">

Utilizo ferramentas de IA, especialmente Claude Code, como apoio à implementação, testes, revisão e documentação. As decisões arquiteturais, validações e responsabilidade técnica permanecem minhas.

<br clear="left">

<sub>Gopher criado por <a href="https://go.dev/blog/gopher">Renée French</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>), em versão monocromática do <a href="https://github.com/devicons/devicon">Devicon</a>.</sub>
