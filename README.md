# BPM — Baía na Palma da Mão

> Um hub digital de utilidade pública para aproximar cidadãos e serviços municipais de Baía da Traição, Paraíba.

![Status](https://img.shields.io/badge/status-prot%C3%B3tipo%20funcional-blue)
![Versão](https://img.shields.io/badge/vers%C3%A3o-v11-informational)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript-orange)
![Backend](https://img.shields.io/badge/backend-localStorage-lightgrey)

O **BPM — Baía na Palma da Mão** é um protótipo de plataforma cívica, desenvolvido para centralizar informações e serviços de interesse público em uma interface simples, acessível e adaptada a dispositivos móveis.

A proposta é reduzir a dispersão de informações, facilitar o acesso aos canais de atendimento e criar um espaço no qual a população possa registrar demandas e apoiar solicitações comunitárias.

O projeto foi concebido como uma solução leve, modular e de baixo custo operacional, que pode servir como demonstração para avaliação e possível adoção pelo poder público municipal.

---

## Objetivos

- Centralizar informações úteis sobre serviços, saúde, ações comunitárias e eventos.
- Facilitar o registro e o acompanhamento de demandas da população.
- Permitir que cidadãos apoiem chamados por meio de votação.
- Dar visibilidade a avisos, atualizações e informações com prazo de validade.
- Oferecer uma experiência mobile-first, com recursos de acessibilidade e personalização.
- Demonstrar uma estrutura modular que possa evoluir com novos serviços.

## Funcionalidades

### Página inicial
- Painel visual com representação ilustrativa das condições do maré.
- Exibição de até três destaques ativos do módulo de Informações e Serviços.
- Avisos vigentes e organização de conteúdos expirados no histórico.

### Informações e Serviços
O módulo reúne quatro áreas:

| Área | Conteúdo |
|---|---|
| Saúde & Unidades | Situação das unidades, avisos de atendimento e endereços alternativos. |
| Ações Comunitárias | Mutirões, campanhas e iniciativas comunitárias. |
| Eventos & Prefeitura | Agenda, eventos, audiências e comunicados. |
| Serviços & Contatos | Informações sobre serviços municipais, coleta e contatos úteis. |

### Chamados comunitários
- Registro e consulta de solicitações.
- Fluxo de acompanhamento: **Aberto → Em andamento → Resolvido**.
- Protocolo sequencial.
- Histórico de atualizações e resposta da equipe.
- Votação para apoiar demandas.
- Ordenação por data ou popularidade.

### Administração
- Área administrativa para gerenciamento dos conteúdos demonstrativos.
- Atualização de informações, avisos, serviços e chamados.
- Controles de publicação e validade dos conteúdos.

> **Atenção:** a autenticação administrativa atual é apenas demonstrativa e funciona no próprio navegador. Ela não oferece segurança adequada para uso público ou produção.

### Personalização e acessibilidade
- Temas Claro, Papel e Noturno.
- Fundos Costeiro, Grade técnica e Liso.
- Paletas de cores e opção de cor personalizada.
- Ajuste automático de contraste.
- Navegação por teclado e atributos ARIA.
- Modais com fechamento por `Escape` e gerenciamento de foco.
- Respeito à preferência do sistema por movimento reduzido.

### Backup e persistência
- Armazenamento local com `localStorage`.
- Exportação e importação de backup em JSON.
- Validação de estrutura e limite de 5 MB para arquivos de backup.
- Migração automática de estados anteriores (`v5` e `v4`) para o schema atual (`v6`).

---

## Tecnologias utilizadas

- **HTML5** — estrutura da aplicação.
- **CSS3** — layout, responsividade, temas e identidade visual.
- **JavaScript Vanilla** — lógica e interações, sem framework.
- **Canvas API** — animação visual ilustrativa da maré.
- **localStorage** — persistência dos dados no navegador.
- **ResizeObserver** e **Page Visibility API** — adaptação e controle da animação.
- **ARIA** — suporte à acessibilidade.

O projeto não exige Node.js, gerenciador de pacotes, compilação ou etapa de build.

## Estrutura do projeto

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

### Principais arquivos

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

---

## Como executar

### Opção 1 — Executar localmente

1. Baixe ou clone este repositório.
2. Extraia os arquivos, caso tenha baixado o ZIP.
3. Abra o arquivo `index.html` em um navegador atualizado.

### Opção 2 — Usar um servidor local

Também é possível executar o projeto com uma extensão como **Live Server**, no Visual Studio Code.

1. Abra a pasta do projeto no VS Code.
2. Inicie o Live Server pelo arquivo `index.html`.
3. A aplicação será aberta no navegador.

Não é necessário instalar dependências.

---

## Acesso demonstrativo

Na versão atual, o projeto inclui dados fictícios para apresentação e testes.

| Campo | Credencial |
|---|---|
| Usuário | `admin` |
| Senha | `bpm123` |

**Importante:** essas credenciais estão presentes no código público e não representam autenticação segura. Não utilize esse acesso para proteger informações reais.

---

## Dados, privacidade e limitações

Esta versão é um **protótipo frontend**. Os dados são armazenados no `localStorage` do navegador, e não em um servidor central.

Isso significa que:

- Os dados ficam associados ao navegador e à origem utilizada.
- Não existe sincronização entre dispositivos ou usuários.
- Limpar os dados do navegador pode apagar o estado salvo, caso não exista backup.
- Os chamados e votos não são compartilhados entre diferentes usuários.
- A área administrativa não possui autenticação segura no servidor.
- A aplicação não possui backend ou banco de dados centralizado.

### Informações sobre a maré

A representação da maré é ilustrativa e seu estágio é informado manualmente. A animação visual não corresponde a uma medição oficial e não consulta uma API meteorológica ou oceanográfica em tempo real.

**Não utilize essa representação para decisões de navegação, segurança ou previsão de condições marítimas.**

### Antes de uma implantação real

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

## Roadmap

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

## Contribuição

Sugestões, identificação de problemas e propostas de melhoria são bem-vindas.

1. Faça um fork do repositório.
2. Crie uma branch para sua alteração.
3. Faça as modificações e teste no navegador.
4. Envie um Pull Request descrevendo o que foi alterado.

Mantenha as alterações compatíveis com a proposta de uma aplicação leve, acessível e sem dependências desnecessárias.

## Licença

Nenhuma licença de uso foi especificada nesta versão. Até que uma licença seja adicionada ao repositório, não presuma permissões de redistribuição, modificação ou uso comercial.

---

## Sobre o projeto

**BPM — Baía na Palma da Mão**  
Protótipo de tecnologia cívica para Baía da Traição — PB.

Desenvolvido como proposta de centralização digital de informações, serviços e participação comunitária.

**Versão:** v11  
**Schema de dados:** v6  
**Tecnologias:** HTML5, CSS3 e JavaScript Vanilla
