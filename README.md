# Templates Micro Frontends

Esta organização contém templates prontos para estudo e uso real de **Micro Frontends framework-agnostic**, com um **Shell Angular** capaz de carregar MFEs em **Angular, React e Vue**, todos integrados via **Custom Elements + Shadow DOM**.

O objetivo é:

- Base reutilizável para projetos reais
- Independência total de framework no Shell

---

## 📦 Shell Angular (`mfe-host`)

Responsável por orquestrar a aplicação.

- Roteamento principal
- Carregamento dinâmico de MFEs via manifest
- Injeção de contexto (auth, theme, locale, capabilities)
- Isolamento por Shadow DOM

Tecnologias:

- Angular (standalone + signals)
- Tailwind CSS
- Custom Elements

---

## 📦 MFE Angular (`mfe-angular`)

Exemplo completo de Micro Frontend Angular.

- Comunicação Shell ↔ MFE
- Uso de ZardUI + Tailwind no Shadow DOM
- Build em arquivo único

---

## 📦 MFE React (`mfe-react`)

Exemplo de MFE React agnóstico.

- React + Vite
- Custom Elements
- Comunicação via contexto
- Nenhuma dependência do Shell

---

## 📦 MFE Vue (`mfe-vue`)

Exemplo de MFE Vue com Shadow DOM.

- Vue 3 + defineCustomElement
- Tailwind v4 com @source
- CSS injetado no Shadow Root

---

## 📦 Bridge (`@templates-micro-frontends/bridge`)

Biblioteca agnóstica de comunicação.

- Eventos
- RPC
- Navegação
- Telemetria

---

## 🎯 Filosofia

- Shell não conhece frameworks
- MFEs não conhecem o Shell
- Comunicação via contrato
- Shadow DOM obrigatório
