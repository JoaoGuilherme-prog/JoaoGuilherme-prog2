# 🛠️ Sistema de Gerenciamento de Ordens de Serviço (TechOS)

O TechOS é uma aplicação desenvolvida para auxiliar empresas de suporte técnico no gerenciamento de ordens de serviço (OS). O sistema busca reduzir gargalos no atendimento, melhorar a organização das solicitações e garantir maior rastreabilidade das atividades realizadas pelos técnicos.

## 🎯 Objetivo do Projeto

O projeto foi desenvolvido para solucionar problemas comuns em empresas de suporte técnico, como falta de organização das solicitações, dificuldade no acompanhamento dos atendimentos e ausência de rastreabilidade do histórico dos clientes.

A aplicação permite:
* Abertura de ordens de serviço
* Atribuição de ordens aos técnicos
* Atualização do status dos atendimentos
* Acompanhamento das ordens em andamento
* Fechamento das ordens de serviço
* Armazenamento do histórico dos atendimentos

O objetivo principal é centralizar o gerenciamento das ordens de serviço, permitindo que a equipe acompanhe o fluxo de atendimento de forma organizada e reduza o risco de solicitações serem esquecidas.

---

## 🚀 Tecnologias Utilizadas

* **Backend:** Node.js, TypeScript, Express, API RESTful
* **Frontend:** React, Tailwind CSS
* **Banco de Dados:** PostgreSQL, Prisma ORM
* **Testes:** Jest
* **Versionamento:** Git, GitHub

---

## 👨‍💻 Solução Tecnológica e Foco no Código

Um dos desafios do projeto foi implementar uma regra de negócio para controlar a quantidade de ordens de serviço ativas atribuídas a cada técnico.

No sistema, um técnico pode possuir no máximo 5 ordens ativas simultaneamente. Antes de realizar uma nova atribuição, a aplicação consulta a quantidade de ordens em andamento daquele profissional.

A regra é implementada na camada de serviço, mantendo a lógica de negócio separada das rotas HTTP:

```typescript
async execute({
  orderId,
  technicianId
}: AssignOrderRequest): Promise<Order> {
  return await this.prisma.\$transaction(async (tx) => {

    // Verifica a quantidade de ordens ativas do técnico
    const activeOrdersCount = await tx.order.count({
      where: {
        technicianId: technicianId,
        status: {
          in: ['IN_PROGRESS', 'PENDING_PARTS']
        }
      }
    });

    // Regra de negócio: limite máximo de 5 ordens ativas
    if (activeOrdersCount >= 5) {
      throw new AppError(
        "O técnico selecionado já atingiu o limite de 5 ordens ativas.",
        400
      );
    }

    // Atualiza a ordem e atribui o técnico
    const updatedOrder = await tx.order.update({
      where: {
        id: orderId
      },
      data: {
        technicianId: technicianId,
        status: 'IN_PROGRESS',
        assignedAt: new Date()
      }
    });

    return updatedOrder;
  });
}
```

### 💡 Explicação da solução

* **Transação atômica:** O uso de `$transaction()` faz com que as operações realizadas dentro da transação sejam tratadas como uma unidade. Caso ocorra uma falha durante o processo, as alterações realizadas pela transação podem ser revertidas.
* **Validação da regra de negócio:** Antes de atribuir uma nova ordem, o sistema verifica a quantidade de ordens ativas do técnico. Caso o limite de cinco ordens seja atingido, a operação é interrompida e a ordem não é alterada.
* **Separação de responsabilidades:** A regra de atribuição está localizada na camada de serviço, enquanto as rotas ficam responsáveis pelo recebimento das requisições HTTP e pelo encaminhamento das operações.
* **Observação sobre concorrência:** O uso de uma transação contribui para a consistência da operação, mas uma transação, isoladamente, não significa necessariamente que duas requisições concorrentes serão executadas uma por vez. Para garantir completamente a regra de limite de ordens em cenários de concorrência, podem ser utilizadas estratégias adicionais de isolamento de transação ou locking, de acordo com o comportamento e a configuração do PostgreSQL.

---

## 🧠 Aprendizados Consolidados

O desenvolvimento do TechOS possibilitou consolidar conhecimentos técnicos e conceitos importantes de engenharia de software.

### Modelagem de Dados Relacionais
Foi adquirida experiência prática na modelagem de entidades e relacionamentos utilizando PostgreSQL e Prisma ORM. Entre os relacionamentos trabalhados estão:
* **Cliente ➡️ Ordens de Serviço:** Relacionamento um-para-muitos.
* **Técnico ➡️ Ordens de Serviço:** Relacionamento um-para-muitos.
* **Técnicos ➡️ Especialidades:** Relacionamento muitos-para-muitos.

A experiência permitiu compreender melhor como representar relacionamentos do domínio da aplicação no banco de dados.

### Tratamento Centralizado de Erros
Foi implementado um mecanismo de tratamento de erros utilizando exceções personalizadas, como `AppError`, juntamente com middlewares do Express. Essa abordagem permite centralizar o tratamento das exceções e retornar respostas mais padronizadas para o frontend.

### Clean Code e SOLID
Durante o desenvolvimento, foram aplicados conceitos de Clean Code e princípios do SOLID, principalmente o Princípio da Responsabilidade Única (SRP). A aplicação foi organizada de forma que diferentes responsabilidades fossem separadas, evitando concentrar regras de negócio diretamente nas rotas HTTP.

### API RESTful
O desenvolvimento da API permitiu consolidar conceitos relacionados à criação de endpoints, métodos HTTP, códigos de status, validação de dados e comunicação entre frontend e backend.

### Testes
O uso do Jest possibilitou praticar a criação de testes unitários para validar comportamentos específicos da aplicação e reduzir o risco de alterações introduzirem erros em funcionalidades existentes.

---

## 📖 Glossário Técnico

* **OS (Ordem de Serviço):** Registro utilizado para representar uma solicitação de atendimento técnico.
* **API RESTful:** Arquitetura utilizada para disponibilizar recursos da aplicação por meio de requisições HTTP.
* **ORM (Object-Relational Mapping):** Ferramenta que permite trabalhar com dados do banco de dados por meio de objetos e estruturas da linguagem de programação, abstraindo parte da complexidade das consultas SQL.
* **Race Condition (Condição de Corrida):** Situação em que o resultado de uma operação pode ser afetado pela execução concorrente de duas ou mais operações sobre os mesmos dados.
* **Transação:** Conjunto de operações de banco de dados tratado como uma unidade, permitindo garantir propriedades de consistência e atomicidade de acordo com a configuração utilizada.
* **Middleware:** Função executada durante o processamento de uma requisição, podendo ser utilizada para tarefas como autenticação, validação e tratamento de erros.

---

## 📌 Conclusão

O desenvolvimento do TechOS permitiu consolidar conhecimentos de desenvolvimento web, construção de APIs, modelagem de bancos de dados, testes automatizados, tratamento de erros e organização de código.

Além da implementação das funcionalidades, o projeto reforçou a importância de documentar decisões técnicas e regras de negócio. Um software bem documentado se torna mais fácil de compreender, avaliar, manter e evoluir.

Dessa forma, o README faz parte da própria solução, funcionando como um ponto de entrada para que outros desenvolvedores possam entender rapidamente qual problema o projeto resolve, quais tecnologias foram utilizadas e quais conhecimentos foram consolidados durante seu desenvolvimento.
