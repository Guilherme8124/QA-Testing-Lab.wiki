# QA Testing Lab

**Laboratório de Testes de Controle de Qualidade**

Bem-vindo à documentação oficial do QA Testing Lab!

O QA Testing Lab é um laboratório web desenvolvido para praticar, organizar e demonstrar conhecimentos de Quality Assurance (QA) e testes de software.

A plataforma permite gerenciar casos de teste, registrar defeitos, acompanhar execuções e gerar relatórios, oferecendo um ambiente de aprendizado e demonstração de processos de qualidade de software.

## 🎯 Objetivo do projeto

Desenvolver um ambiente prático para aplicar conceitos de QA, organização de testes, identificação de defeitos e documentação de resultados.

## 🛠️ Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- LocalStorage
- File API
- Playwright (testes automatizados)

**Integração em evolução:** Supabase.

## 📚 Documentação

- [[Sobre o projeto](https://chatgpt.com/c/Sobre-o-projeto)](Sobre-o-projeto)
- [[Funcionalidades](https://chatgpt.com/c/Funcionalidades)](Funcionalidades)
- [[Instalação e configuração](https://chatgpt.com/c/Instala%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o)](Instalação-e-configuração)
- [[Manual do usuário](https://chatgpt.com/c/Manual-do-usu%C3%A1rio)](Manual-do-usuário)
- [[Documentação técnica](https://chatgpt.com/c/Documenta%C3%A7%C3%A3o-t%C3%A9cnica)](Documentação-técnica)
- [[Casos de teste](https://chatgpt.com/c/Casos-de-teste)](Casos-de-teste)
- [[Roadmap](https://chatgpt.com/c/Roadmap)](Roadmap)
- [[Histórico de versões](https://chatgpt.com/c/Hist%C3%B3rico-de-vers%C3%B5es)](Histórico-de-versões)

## 📌 Status do projeto

O QA Testing Lab está em desenvolvimento contínuo. A versão inicial contempla recursos de gerenciamento de casos de teste, acompanhamento de bugs, testes exploratórios e relatórios.

## 🔗 Links

- **Repositório:** https://github.com/Guilherme8124/QA-Testing-Lab
- **Aplicação:** https://kaleidoscopic-banoffee-295940.netlify.app/

---

Desenvolvido por **Guilherme Lima Vieira**.

*Ideias que se tornam tecnologia.*

# Sobre o QA Testing Lab

## Visão geral

O QA Testing Lab é um projeto desenvolvido com o propósito de estudar e demonstrar práticas de Quality Assurance (QA), proporcionando um ambiente para organizar atividades relacionadas à qualidade de software.

## Problema que busca resolver

Durante o desenvolvimento de software, é importante registrar cenários de teste, acompanhar resultados e documentar defeitos encontrados.

O QA Testing Lab reúne essas atividades em um único ambiente, facilitando a organização e o acompanhamento dos testes.

## Objetivos

- Aplicar fundamentos de testes de software.
- Organizar casos e cenários de teste.
- Registrar e acompanhar defeitos.
- Praticar testes exploratórios.
- Gerar relatórios de qualidade.
- Desenvolver conhecimentos técnicos em QA.

## Público-alvo

- Estudantes de tecnologia.
- Pessoas em formação na área de QA.
- Desenvolvedores.
- Profissionais interessados em testes de software.

## Responsável

**Guilherme Lima Vieira**

Estudante de Técnico em Desenvolvimento de Sistemas no IFMA e desenvolvedor em formação, com interesse em Quality Assurance e desenvolvimento de software.

# Funcionalidades

## Gerenciamento de casos de teste

- Cadastro de casos de teste.
- Edição e exclusão de registros.
- Pesquisa e filtragem.
- Organização dos cenários de teste.

## Dashboard

- Indicadores de casos de teste.
- Acompanhamento dos resultados.
- Visualização de informações sobre defeitos.

## Gerenciamento de bugs

- Registro de defeitos.
- Classificação por prioridade e severidade.
- Informações sobre ambiente.
- Descrição dos passos para reprodução.
- Acompanhamento do status.
- Associação de bugs aos casos de teste.

## Testes exploratórios

- Organização de sessões exploratórias.
- Registro de observações e resultados.

## Relatórios

- Exportação de dados em CSV.
- Backup em JSON.
- Restauração de informações.

## Testes automatizados

O projeto possui estrutura para execução de testes automatizados com Playwright.

## Integrações em evolução

- Supabase: integração com banco de dados.
- Autenticação e gerenciamento de usuários: planejados.

# Instalação e configuração

## Requisitos

- Computador com Windows, Linux ou macOS.
- Navegador atualizado.
- Git (opcional).
- Node.js e npm para executar os testes automatizados.

## Clonar o repositório

```bash
git clone https://github.com/Guilherme8124/QA-Testing-Lab.git
```

Entre na pasta:

```bash
cd QA-Testing-Lab
```

## Executar a aplicação

Abra o arquivo `index.html` em um navegador.

Para uma experiência mais adequada durante o desenvolvimento, recomenda-se utilizar um servidor local.

## Instalar dependências de testes

```bash
npm install
```

Instalar o navegador Chromium para Playwright:

```bash
npx playwright install chromium
```

Executar os testes:

```bash
npm test
```

## Aplicação online

https://kaleidoscopic-banoffee-295940.netlify.app/

# Manual do usuário

## Introdução

Este manual apresenta orientações para utilizar os principais recursos do QA Testing Lab.

## Dashboard

O Dashboard apresenta indicadores gerais sobre os casos de teste e defeitos registrados.

## Casos de teste

O gerenciamento de casos de teste permite:

1. Criar um novo caso.
2. Informar os dados do cenário.
3. Salvar o registro.
4. Consultar os casos cadastrados.
5. Editar ou excluir registros.

## Registro de bugs

Quando um defeito for identificado:

1. Acesse a área de bugs ou utilize a opção de registro disponível no caso de teste.
2. Informe o título do defeito.
3. Descreva o problema.
4. Registre os passos para reprodução.
5. Informe o ambiente.
6. Defina prioridade e severidade.
7. Salve o registro.

## Testes exploratórios

Utilize as sessões exploratórias para registrar atividades de investigação, observações e resultados.

## Relatórios e backups

Utilize os recursos disponíveis para exportar informações em CSV ou realizar backup em JSON.

**Observação:** os nomes dos campos e as opções podem variar conforme a versão da aplicação.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Documentação técnica</span></h1><h2><span>Arquitetura</span></h2><p><span>O QA Testing Lab utiliza uma arquitetura web baseada em tecnologias front-end.</span></p><h2><span>Tecnologias</span></h2>
Tecnologia | Utilização
-- | --
HTML5 | Estrutura da aplicação
CSS3 | Estilização e responsividade
JavaScript | Lógica e funcionalidades
LocalStorage | Persistência local
File API | Importação e exportação de arquivos
Playwright | Automação de testes
Supabase | Integração em desenvolvimento

<h2><span>Estrutura do projeto</span></h2><pre><code><span>QA-Testing-Lab/
├── index.html
├── README.md
├── LICENSE
├── package.json
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   ├── dashboard.js
│   ├── test-cases.js
│   ├── bugs.js
│   ├── exploratory.js
│   └── reports.js
└── tests/</span></code></pre><h2><span>Persistência de dados</span></h2><p><span>A versão inicial utiliza LocalStorage para armazenar informações no navegador.</span></p><p><span>A integração com Supabase está em evolução e depende da conclusão da configuração de banco de dados e das políticas de segurança.</span></p><h2><span>Segurança</span></h2><ul><li><p><span>Não disponibilizar chaves privadas no código público.</span></p></li><li><p><span>Não desativar políticas de Row Level Security (RLS) para contornar erros.</span></p></li><li><p><span>Validar informações recebidas e importadas.</span></p></li><li><p><span>Tratar erros de armazenamento e operações.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Casos de teste</span></h1><h2><span>Objetivo</span></h2><p><span>Documentar cenários de teste utilizados para verificar o comportamento da aplicação.</span></p><h2><span>Modelo de caso de teste</span></h2>
Campo | Descrição
-- | --
ID | Identificador do teste
Título | Nome do cenário
Pré-condições | Condições necessárias
Passos | Ações executadas
Resultado esperado | Comportamento esperado
Resultado obtido | Comportamento observado
Status | Aprovado ou reprovado

<h2><span>Exemplos de cenários</span></h2><h3><span>CT-001 — Cadastro de caso de teste</span></h3><p><strong><span>Objetivo:</span></strong><span> verificar se a aplicação permite cadastrar um caso de teste.</span></p><p><strong><span>Passos:</span></strong></p><ol start="1"><li><p><span>Abrir a aplicação.</span></p></li><li><p><span>Acessar a área de casos de teste.</span></p></li><li><p><span>Selecionar a opção de cadastro.</span></p></li><li><p><span>Preencher os campos obrigatórios.</span></p></li><li><p><span>Salvar.</span></p></li></ol><p><strong><span>Resultado esperado:</span></strong><span> o caso deve ser cadastrado e exibido na listagem.</span></p><h3><span>CT-002 — Pesquisa de caso de teste</span></h3><p><strong><span>Objetivo:</span></strong><span> verificar a pesquisa de registros.</span></p><p><strong><span>Passos:</span></strong></p><ol start="1"><li><p><span>Abrir a listagem.</span></p></li><li><p><span>Digitar um termo existente.</span></p></li><li><p><span>Verificar os resultados.</span></p></li></ol><p><strong><span>Resultado esperado:</span></strong><span> somente os registros correspondentes devem ser apresentados.</span></p><h3><span>CT-003 — Registro de bug</span></h3><p><strong><span>Objetivo:</span></strong><span> verificar o registro de um defeito.</span></p><p><strong><span>Passos:</span></strong></p><ol start="1"><li><p><span>Acessar a área de bugs.</span></p></li><li><p><span>Criar um novo registro.</span></p></li><li><p><span>Informar título e descrição.</span></p></li><li><p><span>Definir prioridade e severidade.</span></p></li><li><p><span>Salvar.</span></p></li></ol><p><strong><span>Resultado esperado:</span></strong><span> o defeito deve ser registrado e exibido na listagem.</span></p><h3><span>CT-004 — Exportação CSV</span></h3><p><strong><span>Objetivo:</span></strong><span> verificar a exportação de dados.</span></p><p><strong><span>Passos:</span></strong></p><ol start="1"><li><p><span>Acessar a área de relatórios.</span></p></li><li><p><span>Solicitar exportação CSV.</span></p></li><li><p><span>Verificar o arquivo gerado.</span></p></li></ol><p><strong><span>Resultado esperado:</span></strong><span> o arquivo deve conter os dados exportados corretamente.</span></p><p><strong><span>Nota:</span></strong><span> estes são cenários propostos para documentação; os resultados precisam ser preenchidos após a execução real dos testes.</span></p></body></html><!--EndFragment-->
</body>
</html>

# Roadmap

## Objetivo

Apresentar a evolução planejada do QA Testing Lab.

## Versão 1 — Laboratório inicial

- [x] Dashboard.
- [x] Gerenciamento de casos de teste.
- [x] Registro de bugs.
- [x] Testes exploratórios.
- [x] Relatórios CSV.
- [x] Backup e restauração JSON.
- [x] Interface responsiva.
- [x] Testes automatizados com Playwright.

## Versão 2 — Integração e persistência online

- [ ] Finalizar integração com Supabase.
- [ ] Implementar autenticação.
- [ ] Configurar políticas RLS.
- [ ] Persistência online dos dados.
- [ ] Gerenciamento de usuários.

## Versão 3 — Recursos avançados

- [ ] Gerenciamento de projetos.
- [ ] Ciclos de teste.
- [ ] Histórico avançado de execuções.
- [ ] Relatórios aprimorados.
- [ ] Testes de API.

## Versão 4 — Evolução inteligente

- [ ] Recursos de apoio com inteligência artificial.
- [ ] Sugestões de cenários de teste.
- [ ] Análise de resultados.
- [ ] Melhorias de produtividade.

**Importante:** o roadmap representa planejamento. Os itens só devem ser marcados como concluídos após implementação e validação.

# Histórico de versões

## v1.1 — Laboratório de QA

Versão inicial aprimorada do QA Testing Lab.

### Recursos

- Dashboard com indicadores.
- Gerenciamento de casos de teste.
- Registro e acompanhamento de bugs.
- Sessões exploratórias.
- Exportação CSV.
- Backup e restauração JSON.
- Melhorias de acessibilidade.
- Tratamento de erros de armazenamento.
- Proteção contra injeção de fórmulas CSV.
- Estrutura de testes automatizados com Playwright.

### Em desenvolvimento

- Integração completa com Supabase.
- Autenticação de usuários.
- Persistência online.

## Próximas versões

As próximas atualizações serão documentadas conforme novas funcionalidades forem implementadas e validadas.

