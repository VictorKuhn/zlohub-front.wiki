# Visão Geral

## Introdução

O frontend do ZloHub é a interface visual projetada para conectar cuidadores e responsáveis, permitindo uma experiência intuitiva e eficiente. Desenvolvido em **ReactJS**, este frontend é o ponto de interação direto entre os usuários e as APIs fornecidas pelos backends (ZloHub e ZloLogin). Ele utiliza modernas práticas de desenvolvimento para garantir responsividade, segurança e escalabilidade.

---

## Propósito do Projeto

O principal objetivo do frontend é fornecer uma plataforma acessível e interativa para:
- **Cuidadores**: Cadastrar-se, visualizar vagas disponíveis, candidatar-se, e gerenciar seus perfis.
- **Responsáveis**: Publicar vagas, gerenciar informações e avaliar candidatos.

Além disso, o frontend executa validações para minimizar problemas nas requisições enviadas aos backends, garantindo um fluxo eficiente e consistente.

---

## Principais Funcionalidades

1. **Autenticação e Gerenciamento de Sessão**:
   - Integração com o microserviço **ZloLogin** para autenticação via tokens JWT.
   - Gerenciamento de sessão com validações contínuas para assegurar segurança.

2. **Cadastro e Edição de Perfis**:
   - Formulários interativos e validados para o cadastro de cuidadores.
   - Integração com o backend para operações de atualização e visualização.

3. **Criação e Gerenciamento de Vagas**:
   - Responsáveis podem criar e gerenciar vagas diretamente pelo frontend.
   - Visualização de vagas disponíveis para cuidadores.

4. **Candidaturas**:
   - Cuidadores podem se candidatar a vagas e acompanhar o status de suas candidaturas.

5. **Validações Frontend**:
   - Reduz erros e inconsistências nos dados enviados para os backends.
   - Experiência do usuário aprimorada com mensagens de feedback.

---

## Integração com Backends

O frontend do ZloHub consome APIs de diferentes serviços para proporcionar uma experiência integrada:

1. **Microserviço de Autenticação (ZloLogin)**:
   - Gerencia autenticação e autorização via JWT.
   - Validações contínuas para manter a segurança das sessões.

2. **Backend do ZloHub**:
   - Responsável pelas funcionalidades de criação de vagas, candidaturas e gerenciamento de cuidadores.

3. **Aplicação Externa para Responsáveis**:
   - Integração para operações específicas relacionadas a responsáveis.

---

## Tecnologias Utilizadas

- **ReactJS**: Biblioteca para construção de interfaces interativas.
- **JavaScript (ES6+)**: Linguagem principal do desenvolvimento.
- **CSS/Styled Components**: Para estilização da interface.
- **Axios**: Para consumo de APIs.
- **React Router**: Gerenciamento de rotas e navegação.
- **Jest**: Testes unitários para componentes principais.

---

## Estrutura do Projeto

O projeto está organizado para facilitar a escalabilidade e a manutenção:

```plaintext
src
├── components          # Componentes reutilizáveis
├── pages               # Páginas principais (rotas da aplicação)
├── styles              # Estilizações globais e específicas
├── App.jsx             # Componente raiz
├── App.test.jsx        # Testes do componente App
├── index.js            # Ponto de entrada
└── reportWebVitals.js  # Métricas de desempenho

Destaques:
- Separação de Componentes: Componentes são organizados para maximizar a reutilização e minimizar duplicação.
- Pages: Cada página corresponde a uma rota específica, como /login, /vagas, etc.