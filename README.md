# BioConect!
Conectando oportunidades, aproximando pessoas.


O **BioConect** é uma plataforma de captação, organização e gerenciamento de leads, desenvolvida para vendedores que desejam ter um controle geral de seus leads, e criar oportunidades de negócio.

A plataforma permite que cada vendedor tenha seu próprio link personalizado de captação, podendo ser adicionado na biografia de suas Redes Sociais. Receba contatos diretamente em sua conta e acompanhe o andamento de cada oportunidade por meio de um painel de controle.

---

## 🌐 Acesso à plataforma

- **Projeto:** BioConect
- **Hospedagem:** GitHub Pages
- **URL:** https://bioconect.github.io/bioconect/
- **Banco de dados:** Supabase
- **Interface:** HTML, CSS e JavaScript

## 🚀 Funcionalidades

### 1. Captação de leads
- Formulário de captação com perguntas estruturadas.
- Identificação automática do vendedor pelo link personalizado.
- Registro de nome, telefone e respostas do interessado.
- Registro de consentimento para contato via WhatsApp.
- Vinculação automática do lead à conta do vendedor.

### 2. Painel do vendedor
- Autenticação individual.
- Dashboard com indicadores de desempenho.
- Contagem de visitas ao formulário.
- Quantidade de leads recebidos.
- Leads em atendimento.
- Leads convertidos.
- Gráfico de visitas dos últimos sete dias.
- Atividades recentes.
- Resumo da operação.

### 3. Gerenciamento de leads
- Listagem individualizada de contatos.
- Pesquisa e filtros por status.
- Atualização do andamento de cada lead.
- Acesso direto ao WhatsApp.
- Registro de atividades.
- Exportação de contatos em CSV.

### 4. Personalização
- Link exclusivo para cada vendedor.
- Configurações de nome e WhatsApp.
- Área Meu Link para compartilhar o formulário.
- Interface adaptada para computadores e dispositivos móveis.
- Opção de sair da conta também na navegação mobile.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura das páginas |
| CSS3 | Design e responsividade |
| JavaScript | Funcionalidades e integração |
| Supabase Auth | Autenticação dos vendedores |
| Supabase Database | Armazenamento dos dados |
| PostgreSQL | Banco de dados relacional |
| Supabase RPC | Operações controladas no banco |
| GitHub Pages | Hospedagem da aplicação |

## 🗄️ Arquitetura

O BioConect utiliza uma arquitetura na qual a hospedagem e o banco de dados trabalham de maneira independente.

**GitHub Pages**
- Hospeda os arquivos da aplicação.
- Disponibiliza o formulário público.
- Disponibiliza o painel dos vendedores.

**Supabase**
- Gerencia a autenticação.
- Armazena os leads.
- Mantém os perfis dos vendedores.
- Registra visitas e atividades.
- Controla as permissões de acesso.

### Estrutura do banco de dados

Principais tabelas utilizadas:

- `seller_profiles` — perfis e identificadores dos vendedores.
- `leads` — contatos captados pelo formulário.
- `page_visits` — registros de visitas.
- `lead_activities` — histórico de atividades.
- `finalized_clients` — clientes convertidos.

## 🔗 Links personalizados

Cada vendedor possui um identificador exclusivo (*slug*).

Exemplo:

`https://bioconect.github.io/bioconect/formulario.html?slug=nome-do-vendedor`

O formulário utiliza esse identificador para localizar o vendedor correspondente e vincular o novo lead à sua conta.

Assim, cada vendedor visualiza somente os contatos associados ao próprio perfil.

## 🔐 Segurança e privacidade

O BioConect utiliza mecanismos de segurança do Supabase:

- Autenticação individual por vendedor.
- Políticas de segurança em nível de linha (RLS).
- Isolamento dos leads por identificação do vendedor.
- Operações controladas por funções do banco de dados.
- Proteção dos dados contra consultas não autorizadas.

A chave `service_role` não deve ser inserida nos arquivos públicos da aplicação.

## 📁 Estrutura do projeto

```text
BioConect/
│
├── Formulario
│
├── Painel integrdo
│
├── README.md
```

## 📱 Responsividade

A plataforma é desenvolvida para funcionar em diferentes dispositivos:

- Computadores.
- Notebooks.
- Tablets.
- Smartphones.

O painel possui navegação adaptada para dispositivos móveis.

## 📌 Desenvolvimento

O BioConect está em desenvolvimento contínuo, com foco na implementação de funcionalidades, segurança, estabilidade e experiência de utilização.

**Objetivo:** oferecer uma solução centralizada para captação, organização e acompanhamento de oportunidades comerciais.

---

© 2026 BioConect. Todos os direitos reservados.
