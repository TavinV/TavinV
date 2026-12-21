# Otávio Vinícius

**Engenheiro de software full stack, com foco em backend**

[LinkedIn](https://linkedin.com/in/otavioviniciusflauzino) · [Flauzino Sistemas](https://flauzinosistemas.com.br/) · [Visage](https://visage.app.br/) · [Genus](https://github.com/TavinV/Genus) · [E&#8209;mail](mailto:otavioviniciusads@gmail.com)

Trabalho com sistemas financeiros em produção na Maquinacode e sou fundador da Flauzino Sistemas, onde desenvolvo produtos próprios de reconhecimento facial e gestão de RH. Atuo da definição da arquitetura à implementação e manutenção.

## Produtos

<table>
  <tr>
    <td width="50%" valign="top">
      <br>
      <a href="https://github.com/TavinV/Genus"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/genus-dark.svg"><img src="assets/genus-light.svg" width="188" alt="Genus"></picture></a>
      <p>Plataforma SaaS de gestão de RH e jornada de trabalho, com reconhecimento facial e ponto eletrônico REP-P.</p>
      <p>Vencedora do Startup Challenge UMC 2026.</p>
      <p><a href="https://github.com/TavinV/Genus">Ver repositório</a></p>
    </td>
    <td width="50%" valign="top">
      <br>
      <a href="https://visage.app.br/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/visage-dark.svg"><img src="assets/visage-light.svg" width="188" alt="Visage"></picture></a>
      <p>Plataforma de reconhecimento facial para automatização de chamadas escolares, com identificação biométrica e anti-spoofing.</p>
      <p>Origem do motor facial usado na Genus.</p>
      <p><a href="https://visage.app.br/">Acessar o site</a></p>
    </td>
  </tr>
</table>

Na Genus, cada marcação recebe um número sequencial e um hash encadeado ao registro anterior. O PostgreSQL é a fonte da verdade e a fila só transporta: o que fica pendente é republicado. O desenho completo está na [documentação de arquitetura](https://github.com/TavinV/Genus/blob/main/docs/architecture/02-arquitetura.md).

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

**Reconhecimento facial e visão computacional.** Detecção, alinhamento, extração de embeddings e identificação com InsightFace e ONNX Runtime, com prova de vida e anti-spoofing em fluxos de baixa latência.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/geometria-facial-dark.svg">
  <img src="assets/geometria-facial-light.svg" width="100%" alt="Malha facial em vista frontal e de perfil, e contornos com cinco pontos de alinhamento: olhos, nariz e cantos da boca.">
</picture>

<sub>Malha facial de referência, de frente e de perfil, e contornos com os cinco pontos de alinhamento: olhos, nariz e cantos da boca.</sub>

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

<sub>Gopher criado por <a href="https://go.dev/blog/gopher">Renée French</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>), em versão monocromática do <a href="https://github.com/devicons/devicon">Devicon</a>. Malha facial do <a href="https://github.com/google-ai-edge/mediapipe">MediaPipe</a> (Apache 2.0).</sub>
