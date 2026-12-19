<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" width="640" alt="Erick Ferreira Thomaz, desenvolvedor full-stack com foco em back-end Java e Spring Boot">
</picture>

**Desenvolvedor full-stack com foco em back-end Java e Spring Boot.**

Construo APIs e ferramentas internas e levo o projeto até o deploy. Front em React/Next.js e infra com Docker completam o trabalho.

📍 São Paulo · 💼 Sette / Orla · [LinkedIn](https://www.linkedin.com/in/erickfth/) · [oblyvium.com.br](https://oblyvium.com.br/)

---

## Em destaque

### Launcher do Oblyvium: atualizar o modpack sem apagar o que o jogador configurou

<sub>Electron · Node.js · fork do <a href="https://github.com/dscalzi/HeliosLauncher">Helios Launcher</a> (MIT) · contribuí com a migração das instâncias do modpack</sub>

| | |
|:--|:--|
| **Problema** | A cada versão nova do modpack, o jogador perdia mods, mundos, shaders e perfis. O ID da instância carregava a versão, então cada versão abria uma pasta vazia, e a checagem de MD5 em todo arquivo sobrescrevia as configurações. |
| **Decisão** | IDs fixos, sem versão, com migração da instância mais recente; configurações baixadas só quando faltam; release em duas etapas: launcher obrigatório primeiro, distribuição depois. |
| **Depois** | O caso de quem jogou entre as duas etapas apareceu no mesmo dia e foi tratado na versão seguinte. |
| **Onde ver** | [PR #42](https://github.com/OblyviumRP/OblyviumLauncher/pull/42) (a mudança e o raciocínio) · [PR #43](https://github.com/OblyviumRP/OblyviumLauncher/pull/43) (o caso de borda) |

### Outros projetos públicos

- **[JDA-Command](https://github.com/ErickFThomaz/JDA-Command)** · Java · biblioteca de comandos para bots de Discord com JDA. Onde a história com Java começou (2021, arquivado).
- **[ImcApp](https://github.com/ErickFThomaz/ImcApp)** · React Native · TypeScript · app de IMC com histórico, projeto final da disciplina de mobile na UNG.

---

## Stack

**Back-end** <kbd>Java</kbd> <kbd>Spring Boot</kbd> <kbd>Kotlin</kbd> <kbd>Node.js</kbd> <kbd>NestJS</kbd><br>
**Dados** <kbd>MySQL</kbd> <kbd>SQL Server</kbd> <kbd>MongoDB</kbd><br>
**Front e mobile** <kbd>JavaScript</kbd> <kbd>TypeScript</kbd> <kbd>React</kbd> <kbd>Next.js</kbd> <kbd>Vite</kbd> <kbd>Tailwind</kbd> <kbd>React Native</kbd> <kbd>Ionic</kbd> <kbd>Capacitor</kbd><br>
**Build e infra** <kbd>Gradle</kbd> <kbd>Docker</kbd> <kbd>Linux</kbd> <kbd>Nginx</kbd> <kbd>Git</kbd> <kbd>GitHub Actions</kbd><br>
**Discord** <kbd>JDA</kbd> <kbd>discord.js</kbd>

---

## Trajetória

```text
2020  primeiros bots de Discord em Java
2021  PROA: Java, HTML/CSS, MySQL
      lib de comandos para JDA
2022  bots maiores, CI no Actions
2023  front: React, React Native
2025  APIs: Spring Boot + JWT, NestJS
2026  Oblyvium: plugins, launcher, site
```

**Agora:** mantenho o launcher do Oblyvium, servidor de Minecraft RP medieval, e estudo arquitetura de SaaS. Também trabalho na OblyviumAPI, a base em Java compartilhada pelos plugins do servidor. A maior parte do código do servidor é privada; o launcher é público em [OblyviumRP](https://github.com/OblyviumRP).
