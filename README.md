<div align="center">

# 🌊 BPM — Baía na Palma da Mão

### Tecnologia cívica para conectar pessoas, serviços e informações públicas.

<p>
  <img src="https://img.shields.io/badge/STATUS-PROT%C3%93TIPO%20FUNCIONAL-168AAD?style=for-the-badge&logo=github" alt="Status: protótipo funcional">
  <img src="https://img.shields.io/badge/VERS%C3%83O-v11-264653?style=for-the-badge" alt="Versão 11">
  <img src="https://img.shields.io/badge/SCHEMA-v6-2A9D8F?style=for-the-badge" alt="Schema v6">
</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Vanilla_JS-sem%20framework-F0DB4F?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/Backend-localStorage-6C757D?style=flat-square&logo=googlechrome&logoColor=white" alt="Persistência local">
</p>

<p>
  <a href="#-sobre-o-projeto">Sobre</a> •
  <a href="#-funcionalidades">Funcionalidades</a> •
  <a href="#-tecnologias">Tecnologias</a> •
  <a href="#-instalação">Instalação</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

</div>

---

## 📌 Sobre o projeto

O **BPM — Baía na Palma da Mão** é um protótipo de plataforma cívica desenvolvido para centralizar informações e serviços de interesse público em **Baía da Traição, Paraíba**.

A proposta é reduzir a dispersão de informações, facilitar o acesso aos canais de atendimento e criar um espaço no qual a população possa registrar demandas e apoiar solicitações comunitárias.

O projeto foi concebido como uma solução **leve, modular e mobile-first**, com baixo custo operacional e possibilidade de evolução conforme as necessidades do município.

> **Problema:** informações públicas espalhadas e ausência de um canal digital centralizado.  
> **Solução:** um hub cívico simples para serviços, comunicados e participação comunitária.  
> **Impacto esperado:** mais acesso à informação, visibilidade das demandas e aproximação entre população e gestão pública.

## 🎯 Objetivos

- Centralizar informações úteis sobre serviços, saúde, ações comunitárias e eventos.
- Facilitar o registro e o acompanhamento de demandas da população.
- Permitir que cidadãos apoiem chamados por meio de votação.
- Dar visibilidade a avisos, atualizações e informações com prazo de validade.
- Oferecer uma experiência adaptada a dispositivos móveis.
- Demonstrar uma estrutura modular que possa evoluir com novos serviços.

## ✨ Funcionalidades

### 🏠 Página inicial
- Painel visual costeiro com representação ilustrativa da maré.
- Exibição de até três destaques ativos do módulo de Informações e Serviços.
- Avisos vigentes e organização de conteúdos expirados no histórico.

### 🏥 Informações e Serviços

O módulo reúne quatro áreas:

| Área | Conteúdo |
|---|---|
| **Saúde & Unidades** | Situação das unidades, avisos de atendimento e endereços alternativos. |
| **Ações Comunitárias** | Mutirões, campanhas e iniciativas comunitárias. |
| **Eventos & Prefeitura** | Agenda, eventos, audiências e comunicados. |
| **Serviços & Contatos** | Informações sobre serviços municipais, coleta e contatos úteis. |

### 📣 Chamados comunitários
- Registro e consulta de solicitações.
- Fluxo de acompanhamento: **Aberto → Em andamento → Resolvido**.
- Protocolo sequencial.
- Histórico de atualizações e resposta da equipe.
- Votação para apoiar demandas.
- Ordenação por data ou popularidade.

### 🛠️ Administração
- Área administrativa para gerenciamento dos conteúdos demonstrativos.
- Atualização de informações, avisos, serviços e chamados.
- Controles de publicação e validade dos conteúdos.

> ⚠️ **Atenção:** a autenticação administrativa atual é apenas demonstrativa e funciona no próprio navegador. Não oferece segurança adequada para uso público ou produção.

### ♿ Personalização e acessibilidade
- Temas Claro, Papel e Noturno.
- Fundos Costeiro, Grade técnica e Liso.
- Paletas de cores e opção de cor personalizada.
- Ajuste automático de contraste.
- Navegação por teclado e atributos ARIA.
- Modais com fechamento por `Escape` e gerenciamento de foco.
- Respeito à preferência do sistema por movimento reduzido.

### 💾 Persistência e backup
- Armazenamento local com `localStorage`.
- Exportação e importação de backup em JSON.
- Validação de estrutura e limite de 5 MB para arquivos de backup.
- Migração automática de estados anteriores (`v5` e `v4`) para o schema atual (`v6`).

---

## 🧰 Tecnologias

| Tecnologia | Aplicação |
|---|---|
| **HTML5** | Estrutura da aplicação. |
| **CSS3** | Layout, responsividade, temas e identidade visual. |
| **JavaScript Vanilla** | Lógica e interações, sem framework. |
| **Canvas API** | Animação visual ilustrativa da maré. |
| **localStorage** | Persistência dos dados no navegador. |
| **ResizeObserver** | Adaptação da animação ao tamanho do elemento. |
| **Page Visibility API** | Controle da animação quando a página não está visível. |
| **ARIA** | Recursos de acessibilidade. |

**Sem dependências de build:** o projeto não exige Node.js, gerenciador de pacotes ou etapa de compilação.

## 🗂️ Estrutura do projeto

```text
bpm-baia-na-palma-da-mao/
├── index.html
├── README.md
├── assets/
│   ├── css/
│   │   └── styles.css
│   └── js/
│       ├── app.js
│       ├── data-service.js
│       └── tide-canvas.js
├── addons/
│   └── informacoes-servicos/
│       └── addon.json
└── data/
    ├── addons-manifest.json
    ├── seed-demo.js
    └── seed-demo.json
```

### Arquivos principais

| Arquivo | Responsabilidade |
|---|---|
| `index.html` | Estrutura principal, navegação, áreas da aplicação e carregamento dos scripts. |
| `assets/css/styles.css` | Estilos, responsividade, temas, cores e componentes visuais. |
| `assets/js/app.js` | Renderização das telas, interações, chamados, votos e administração. |
| `assets/js/data-service.js` | Persistência, validação, migração e backup dos dados. |
| `assets/js/tide-canvas.js` | Animação ilustrativa da maré e controle de desempenho. |
| `data/addons-manifest.json` | Manifesto dos módulos registrados. |
| `addons/informacoes-servicos/addon.json` | Definição do módulo de Informações e Serviços. |
| `data/seed-demo.js` | Carregamento dos dados de demonstração. |
| `data/seed-demo.json` | Conjunto de dados demonstrativos. |

## 🧭 Arquitetura simplificada

```mermaid
flowchart TD
    A["index.html"] --> B["Interface e navegação"]
    B --> C["app.js"]
    C --> D["data-service.js"]
    C --> E["tide-canvas.js"]
    D --> F[("localStorage")]
    D --> G["Backup JSON"]
    C --> H["Manifesto de Addons"]
    H --> I["Informações e Serviços"]
```

A aplicação funciona inteiramente no navegador. A camada de serviço concentra operações de dados, enquanto a interface controla a apresentação e as interações.

---

## 🚀 Instalação

### Executar localmente

1. Baixe ou clone este repositório.
2. Extraia os arquivos, caso tenha baixado o ZIP.
3. Abra `index.html` em um navegador atualizado.

### Executar com Live Server

1. Abra a pasta do projeto no Visual Studio Code.
2. Instale ou habilite a extensão **Live Server**.
3. Clique com o botão direito em `index.html`.
4. Selecione **Open with Live Server**.

Não é necessário instalar dependências.

## 🔐 Acesso demonstrativo

A versão atual inclui dados fictícios para apresentação e testes.

| Campo | Credencial |
|---|---|
| Usuário | `admin` |
| Senha | `bpm123` |

> **Segurança:** essas credenciais estão presentes no código público e não representam autenticação segura. Não utilize esse acesso para proteger informações reais.

---

## ⚠️ Dados, privacidade e limitações

Esta versão é um **protótipo frontend**. Os dados são armazenados no `localStorage` do navegador, e não em um servidor centralizado.

Isso significa que:

- Os dados ficam associados ao navegador e à origem utilizada.
- Não existe sincronização entre dispositivos ou usuários.
- Limpar os dados do navegador pode apagar o estado salvo, caso não exista backup.
- Chamados e votos não são compartilhados entre diferentes usuários.
- A área administrativa não possui autenticação segura no servidor.
- A aplicação não possui backend ou banco de dados centralizado.

### 🌊 Sobre a informação de maré

A representação da maré é ilustrativa e seu estágio é informado manualmente. A animação visual não corresponde a uma medição oficial e não consulta uma API meteorológica ou oceanográfica em tempo real.

**Não utilize essa representação para decisões de navegação, segurança ou previsão de condições marítimas.**

### 🏗️ Antes de uma implantação real

Para evoluir o protótipo para um serviço municipal, será necessário:

- Implementar backend e banco de dados centralizado.
- Criar autenticação e autorização seguras para cidadãos e administradores.
- Definir políticas de proteção, retenção e acesso aos dados.
- Validar e cadastrar telefones e canais oficiais da prefeitura.
- Confirmar endereços, horários e rotas dos serviços municipais e unidades de saúde.
- Integrar fontes confiáveis para informações atualizadas, quando aplicável.
- Planejar testes, monitoramento, hospedagem e manutenção.
- Avaliar a implementação de uma PWA para melhorar a experiência de uso.

---

## 🗺️ Roadmap

- [x] Estrutura inicial da plataforma.
- [x] Centralização de Informações e Serviços.
- [x] Sistema demonstrativo de chamados comunitários.
- [x] Votação e ordenação por popularidade.
- [x] Histórico e validade de conteúdos.
- [x] Persistência local e backup JSON.
- [x] Temas, personalização e melhorias de acessibilidade.
- [ ] Backend e banco de dados centralizados.
- [ ] Autenticação segura e perfis de acesso.
- [ ] Sincronização entre usuários e dispositivos.
- [ ] Integração com canais e dados oficiais do município.
- [ ] PWA e preparação para implantação.

---

## 🤝 Contribuição

Sugestões, identificação de problemas e propostas de melhoria são bem-vindas.

1. Faça um fork do repositório.
2. Crie uma branch para sua alteração.
3. Faça as modificações e teste no navegador.
4. Envie um Pull Request descrevendo o que foi alterado.

Mantenha as alterações compatíveis com a proposta de uma aplicação leve, acessível e sem dependências desnecessárias.

## 📄 Licença

Nenhuma licença de uso foi especificada nesta versão. Até que uma licença seja adicionada ao repositório, não presuma permissões de redistribuição, modificação ou uso comercial.

---

## 📊 Painel do repositório

> Os indicadores abaixo usam serviços externos e dependem do endereço público do repositório. Substitua `SEU_USUARIO` pelo seu usuário ou organização do GitHub. O nome do repositório considerado é `BPM-Baia-na-Palma-da-Mao`. O gráfico opcional mostra a atividade pública do perfil mantenedor, não apenas deste repositório.

<div align="center">

### Indicadores do GitHub

<p>
  <a href="https://github.com/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao/stargazers">
    <img src="https://img.shields.io/github/stars/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao?style=for-the-badge&logo=github&label=Stars" alt="GitHub Stars">
  </a>
  <a href="https://github.com/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao/network/members">
    <img src="https://img.shields.io/github/forks/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao?style=for-the-badge&logo=git&label=Forks" alt="GitHub Forks">
  </a>
  <a href="https://github.com/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao/issues">
    <img src="https://img.shields.io/github/issues/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao?style=for-the-badge&logo=github&label=Issues" alt="GitHub Issues">
  </a>
  <a href="https://github.com/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao/commits/main">
    <img src="https://img.shields.io/github/last-commit/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao?style=for-the-badge&logo=github&label=Último%20commit" alt="Último commit">
  </a>
  <img src="https://img.shields.io/github/languages/count/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao?style=for-the-badge&label=Linguagens" alt="Quantidade de linguagens">
  <img src="https://img.shields.io/github/languages/top/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao?style=for-the-badge&label=Principal%20linguagem" alt="Principal linguagem do repositório">
</p>

### Estatísticas do projeto

<a href="https://github.com/SEU_USUARIO/BPM-Baia-na-Palma-da-Mao">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=SEU_USUARIO&repo=BPM-Baia-na-Palma-da-Mao&theme=tokyonight&hide_border=true" alt="Card do repositório BPM">
</a>

### Atividade pública do perfil mantenedor (opcional)

<a href="https://github.com/SEU_USUARIO">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=SEU_USUARIO&theme=tokyo-night&hide_border=true&area=true" alt="Gráfico de contribuições públicas do mantenedor" width="95%">
</a>

</div>

> **Nota:** os cards de estatísticas são serviços de terceiros. Eles podem apresentar indisponibilidade, limites de requisição ou demora na atualização. Os badges do Shields.io consultam informações públicas do GitHub.

---

<div align="center">

### 🌴 BPM — Baía na Palma da Mão

**Informação pública mais acessível. Participação comunitária mais próxima.**

Baía da Traição — PB · Versão v11 · Schema v6

</div>
