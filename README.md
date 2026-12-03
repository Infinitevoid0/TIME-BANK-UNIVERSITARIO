# Banco de Tempo Universitário

Plataforma de banco de tempo para estudantes da UFSC: quem oferece uma ajuda (monitoria, revisão, apoio técnico) recebe horas de crédito, que podem ser usadas para pedir ajuda a outras pessoas. Cada hora de ajuda vale um crédito de tempo.

Projeto desenvolvido em 2026 no curso de Tecnologias da Informação e Comunicação da UFSC, Campus Araranguá, em três Trabalhos de Conclusão de Curso coordenados entre si:

| Parte | Autor |
|---|---|
| Backend (API, regras de negócio, dados e segurança) | Theo de Souza Gerhardt |
| Interface e experiência do usuário | Gabriel Guterro |
| Engenharia de Requisitos | Gabriel Scotti |

Orientação: Profa. Aline de Brittos Valdati, Dra.

## Índice

- [Versões](#versões)
- [Como funciona uma troca](#como-funciona-uma-troca)
- [Arquitetura](#arquitetura)
- [Regras, integridade e segurança](#regras-integridade-e-segurança)
- [Executar com Docker](#executar-com-docker)
- [Executar sem Docker](#executar-sem-docker)
- [Testes](#testes)
- [Documentação](#documentação)
- [Limitações conhecidas](#limitações-conhecidas)

## Versões

| Versão | Ramo | Commit | Data | Descrição |
|---|---|---|---|---|
| V0 | `main` | `a2e1806` | ago. 2026 | Versão inicial, revisada antes do uso pelos alunos |
| V1 | `teste-turma` | `557894a` | 04/11/2026 | Versão corrigida, usada pelos alunos voluntários |
| V2 | `melhorias-pos-teste` | `b7af543` | 19/11/2026 | Segundo ciclo: avisos, página de conversas e ajustes na interface |

O TCC do backend analisa as versões V1 e V2 nos commits indicados acima. Os commits posteriores a `b7af543` no ramo `melhorias-pos-teste` são ajustes feitos depois da análise.

## Como funciona uma troca

1. Uma pessoa publica uma oferta, que passa pela moderação. A moderação pode aprovar, recusar ou pedir correção.
2. Outra pessoa pede a oferta aprovada. As horas de quem pede ficam reservadas.
3. As duas partes conversam pelo chat da troca e, depois da ajuda, enviam comprovantes (PDF, PNG ou JPEG).
4. A moderação confere os comprovantes. Ao validar, as horas vão para quem ofereceu. Ao invalidar ou cancelar, voltam para quem pediu.

A atividade passa por dez estados. As transições permitidas estão em uma única tabela no código (`BancoTempo.Api/Services/TransicoesAtividade.cs`), descrita em [`docs/maquina-de-estados.md`](docs/maquina-de-estados.md). Ações fora dessa tabela são recusadas com o código 409.

## Arquitetura

- **API RESTful:** ASP.NET Core 8 (C#), com Entity Framework Core.
- **Banco de dados:** PostgreSQL 16, com migrações aplicadas pela própria API ao iniciar.
- **Interface:** React com Vite e Tailwind CSS.
- **Servidor web:** nginx, que entrega a interface e repassa para a API as requisições que começam por `/api`. Assim, interface e API ficam na mesma origem.

| Pasta | Conteúdo |
|---|---|
| `BancoTempo.Api/` | API: controllers, DTOs, modelos, serviços e migrações |
| `BancoTempo.Tests/` | Testes automatizados (xUnit) |
| `banco-tempo-front/` | Interface web |
| `docs/` | Contrato da API, máquina de estados, casos de teste e registros do teste com os alunos |
| `scripts/` | Preparação do ambiente de teste e verificação da API |

## Regras, integridade e segurança

- **Autenticação:** token JWT com validade limitada. A identidade de quem faz a requisição vem sempre do token, nunca do conteúdo enviado.
- **Autorização:** três papéis (aluno, moderador e administrador) e verificação do vínculo com o recurso. Só as partes de uma troca e a moderação acessam o chat, os comprovantes e os detalhes da troca. O cadastro cria sempre uma conta de aluno.
- **Dados mínimos:** entradas e respostas usam DTOs. Outras pessoas aparecem só com identificador e nome de exibição, sem e-mail, saldo ou papel.
- **Horas e concorrência:** o estado da troca e o saldo mudam na mesma transação, com atualizações condicionais. Pedidos simultâneos para a mesma oferta resultam em um único pedido aceito (os demais recebem 409). Pedidos sem horas suficientes recebem 422. O banco tem restrição `CHECK` que impede saldo negativo.
- **Conteúdo e arquivos:** a descrição das ofertas é sanitizada no servidor. Os comprovantes são aceitos pela assinatura do arquivo (PDF, PNG ou JPEG, até 10 MB), ficam fora da área pública e só são entregues por rota autorizada.
- **Limite de requisições:** 300 por minuto por pessoa, 10 por minuto para criar ofertas, pedidos e mensagens, e 120 por minuto por endereço IP nas rotas públicas.
- **Senhas:** armazenadas com bcrypt, com no mínimo 8 caracteres no cadastro.
- **Registro de eventos:** cada ação gera um evento com data, tipo, estados e variação de horas, sem nome, e-mail, endereço IP ou conteúdo de mensagens. A exportação, restrita à administração, usa pseudônimos.

## Executar com Docker

Pré-requisitos: Docker e Docker Compose.

```bash
git clone https://github.com/Infinitevoid0/TIME-BANK-UNIVERSITARIO.git
cd TIME-BANK-UNIVERSITARIO
docker compose up -d --build
```

| Serviço | Endereço |
|---|---|
| Interface | http://localhost:5173 |
| API (Swagger) | http://localhost:5067/swagger |
| PostgreSQL | `localhost:5432` (banco `timebank`) |

O `docker-compose.yml` sobe a API em modo Development e serve apenas para uso local: as senhas que aparecem nele não devem ser usadas em outro ambiente. Em Development, a API gera uma chave temporária para os tokens (as sessões caem quando a API reinicia) e cria as contas de exemplo abaixo.

| Papel | E-mail | Senha |
|---|---|---|
| Aluno | `joao.estudante@grad.ufsc.br` | `123456` |
| Moderador | `moderador@ufsc.br` | `senhaForte123` |
| Administrador | `admin@ufsc.br` | `admin123` |

Fora de Development, a API não sobe sem a variável `Jwt__Chave` (32 bytes ou mais), e as contas da equipe vêm de variáveis de ambiente (seção `Equipe`), sem contas de exemplo.

Comandos úteis:

```bash
docker compose logs -f     # acompanhar os registros
docker compose down        # parar
docker compose down -v     # parar e apagar os dados do banco
```

## Executar sem Docker

Pré-requisitos: .NET 8 SDK, Node.js 18 ou superior e PostgreSQL rodando localmente.

1. Crie um banco vazio chamado `timebank`. As tabelas são criadas pelas migrações quando a API inicia.
2. Em `BancoTempo.Api/`, copie `appsettings.example.json` para `appsettings.json` e ajuste a `ConnectionStrings:DefaultConnection` com o usuário e a senha do seu PostgreSQL.
3. Suba a API:
   ```bash
   cd BancoTempo.Api
   dotnet run
   ```
   A API escuta em http://localhost:5067, com o Swagger em `/swagger`.
4. Em outro terminal, suba a interface:
   ```bash
   cd banco-tempo-front
   npm install
   npm run dev
   ```
   Acesse http://localhost:5173. Em desenvolvimento, o Vite repassa `/api` para http://localhost:5067.

## Testes

Os testes enviam requisições HTTP à API em execução e conferem o código de status, a resposta e o efeito no banco. O PostgreSQL 16 é criado em contêiner a cada execução (Testcontainers), por isso o Docker precisa estar rodando.

```bash
dotnet test BancoTempo.Tests
```

Na versão V2 (`b7af543`), a suíte tinha 30 casos (24 do primeiro ciclo e 6 do segundo), todos aprovados. Cada caso, com entrada, resultado esperado e resultado obtido, está em [`docs/casos-de-teste.md`](docs/casos-de-teste.md).

## Documentação

| Arquivo | Conteúdo |
|---|---|
| [`docs/contrato-api.md`](docs/contrato-api.md) | Rotas, formatos e códigos de erro da API |
| [`docs/maquina-de-estados.md`](docs/maquina-de-estados.md) | Estados da atividade e transições permitidas |
| [`docs/casos-de-teste.md`](docs/casos-de-teste.md) | Casos de teste e resultados |
| [`docs/diagnostico-teste-turma.md`](docs/diagnostico-teste-turma.md) | Revisão da versão inicial (V0) |
| [`docs/decisoes-teste-turma.md`](docs/decisoes-teste-turma.md) | Decisões tomadas para o uso pelos alunos |
| [`docs/roteiro-teste-turma.md`](docs/roteiro-teste-turma.md) | Roteiro do dia do uso pelos alunos |
| [`docs/pendencias-pos-teste.md`](docs/pendencias-pos-teste.md) | Pendências registradas depois do uso |

## Limitações conhecidas

- Não há verificação de posse do e-mail no cadastro.
- Não há redefinição de senha.
- Cada oferta admite uma única troca, e não há pedido de ajuda sem oferta prévia.
- Os avisos existem só dentro da plataforma, sem envio por e-mail.
- Não foram feitos testes de carga.
- O tráfego cifrado (HTTPS) depende da infraestrutura de publicação, e não da aplicação.
