# Fluxo de Navegação e Funcionalidades

## Introdução

Esta seção descreve como o frontend do ZloHub organiza as rotas, interações e funcionalidades principais da aplicação. O objetivo é garantir que o usuário tenha uma experiência fluida e intuitiva, utilizando validações e navegações baseadas em regras de negócio e autenticação.

---

## Estrutura das Rotas

O sistema de navegação foi implementado utilizando o **React Router**, permitindo rotas dinâmicas e protegidas. Abaixo estão as principais rotas da aplicação:

1. **Rotas Públicas**:
   - `/login`: Página para autenticação do usuário.
   - `/register`: Página de cadastro para cuidadores.
   - `/home`: Página inicial com informações gerais sobre o ZloHub.

2. **Rotas Protegidas** (Acessíveis apenas após autenticação):
   - `/dashboard`: Painel principal com informações baseadas na role do usuário (Cuidador ou Responsável).
   - `/vagas`: Listagem de vagas disponíveis para cuidadores.
   - `/minhas-vagas`: Página para que responsáveis visualizem e gerenciem suas vagas.
   - `/candidaturas`: Página para que cuidadores acompanhem o status de suas candidaturas.

3. **Rotas Dinâmicas**:
   - `/vaga/:id`: Exibe os detalhes de uma vaga específica.
   - `/perfil`: Permite ao usuário editar suas informações pessoais.

As rotas protegidas utilizam validação do token JWT retornado pelo microserviço de autenticação. Caso o token esteja inválido ou expirado, o usuário será redirecionado para a página de login.

---

## Funcionalidades Principais

### **1. Autenticação**
- Integração com o microserviço de login para validar credenciais.
- Utilização de **tokens JWT** para gerenciar sessões.
- Redirecionamento automático em caso de falhas na autenticação ou token expirado.

### **2. Cadastro de Usuários**
- Formulários otimizados e validados no frontend para minimizar erros.
- Dados enviados ao backend correspondente (cuidador ou responsável).

### **3. Gerenciamento de Vagas**
- Listagem de vagas disponíveis para cuidadores com filtros dinâmicos.
- Criação, edição e exclusão de vagas por responsáveis.

### **4. Candidaturas**
- Cuidadores podem se candidatar a vagas com envio de mensagens personalizadas.
- Status das candidaturas visível em tempo real.

### **5. Validação de Sessões**
- Validação constante do token JWT para proteger rotas e garantir segurança.
- Desconexão automática em caso de manipulação ou expiração do token.

---

## Fluxo de Navegação

1. **Usuário não autenticado**:
   - Ao acessar uma rota protegida sem estar autenticado, o usuário será redirecionado para `/login`.
   - Após realizar login, será direcionado para `/dashboard`.

2. **Usuário autenticado (Cuidador)**:
   - Pode visualizar `/vagas`, suas `/candidaturas` e alterar seus dados em `/perfilCuidador`.
   - Não possui acesso às páginas relacionadas a responsáveis, como `/minhas-vagas`.

3. **Usuário autenticado (Responsável)**:
   - Pode visualizar e gerenciar suas vagas em `/minhas-vagas` e criar novas vagas.
   - Pode visualizar os candidatos para as suas vagas em `/candidatos` e aceitar/recusar candidatos para as vagas criadas.
   - Pode alterar seus dados em `/perfilResponsavel`
   - Não possui acesso às funcionalidades de cuidador.

4. **Fluxo de token JWT inválido ou expirado**:
   - Usuário será desconectado e redirecionado para `/login`.

---

## Possíveis Melhorias e Futuros Recursos

- **Notificações em Tempo Real**: Utilização de WebSockets para notificações de candidaturas.
- **Busca Avançada**: Melhorar filtros para vagas e cuidadores.
- **Aprimoramento de Validações**: Expandir mensagens de erro no frontend para maior clareza ao usuário.