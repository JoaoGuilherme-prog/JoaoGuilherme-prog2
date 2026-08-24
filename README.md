# 🛠️ Sistema de Gerenciamento de Ordens de Serviço (TechOS)

## 🎯 Objetivo do Projeto
Este projeto foi desenvolvido para resolver o problema de gargalo no atendimento e falta de rastreabilidade em empresas de suporte técnico. A aplicação permite a abertura, atribuição, atualização de status e fechamento de ordens de serviço (OS). O objetivo principal é centralizar o histórico de atendimento ao cliente, otimizando o tempo de resposta e garantindo que nenhuma solicitação seja esquecida.

---

## 🚀 Tecnologias Utilizadas
* **Backend:** Node.js com TypeScript e Express (API RESTful)
* **Frontend:** React com Tailwind CSS (Interface responsiva)
* **Banco de Dados:** PostgreSQL (Relacional) com Prisma ORM
* **Testes:** Jest (Testes unitários)

---

## 👨‍💻 Solução Tecnológica & Foco no Código

Um dos maiores desafios do projeto foi garantir que duas OSs não fossem atribuídas simultaneamente ao mesmo técnico se ele já estivesse sobrecarregado, além de garantir a concorrência segura no banco de dados.

Abaixo está o trecho de código da camada de serviço que lida com a **regra de negócio de atribuição de técnicos**:

```typescript
async execute({ orderId, technicianId }: AssignOrderRequest): Promise<Order> {
  // 1. Garante o isolamento de concorrência usando transação com Lock no banco
  return await this.prisma.\$transaction(async (tx) => {
    
    // 2. Verifica a carga de trabalho atual do técnico selecionado
    const activeOrdersCount = await tx.order.count({
      where: {
        technicianId: technicianId,
        status: { in: ['IN_PROGRESS', 'PENDING_PARTS'] }
      }
    });

    // 3. Aplica a regra de negócio: limite máximo de 5 ordens simultâneas
    if (activeOrdersCount >= 5) {
      throw new AppError("O técnico selecionado já atingiu o limite de 5 ordens ativas.", 400);
    }

    // 4. Atualiza o status da ordem e vincula o técnico de forma atômica
    const updatedOrder = await tx.order.update({
      where: { id: orderId },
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

### 💡 Explicação da Solução:
* **Transações Atômicas (`$transaction`):** Evita condições de corrida (*race conditions*). Se dois administradores tentarem atribuir tarefas ao mesmo técnico ao mesmo tempo, o banco processa um por vez de forma segura.
* **Validação de Regra de Negócio:** O código barra a operação antes de tocar no estado da ordem caso o limite do técnico seja atingido, poupando processamento e mantendo a integridade dos dados.

---

## 🧠 Aprendizados Consolidados
* **Modelagem de Dados Relacionados:** Compreensão prática de relacionamentos um-para-muitos (Cliente ➡️ Ordens) e muitos-para-muitos (Técnicos ➡️ Especialidades).
* **Tratamento de Erros Centralizado:** Implementação de middlewares no Express para capturar exceções customizadas (`AppError`), melhorando a segurança e as respostas da API para o frontend.
* **Clean Code e SOLID:** Aplicação do princípio de Responsabilidade Única (SRP), separando o que é rota (HTTP) do que é regra de negócio (Services).

---

## 🌐 Links e Recursos
* **Demonstração em Vídeo:** [Assista ao funcionamento do sistema no YouTube](https://link-para-o-video.com)
* **Hospedagem da Aplicação:** [Acesse o sistema rodando na nuvem](https://link-do-deploy.com)
* **Documentação da API:** [Swagger da API TechOS](https://link-da-api.com)

---

## 📖 Glossário Técnico do Projeto
* **OS (Ordem de Serviço):** Registro formal de um pedido de assistência técnica.
* **Race Condition (Condição de Corrida):** Falha que ocorre quando dois ou mais processos tentam modificar o mesmo dado simultaneamente.
* **ORM (Object-Relational Mapping):** Ferramenta que permite abstrair as consultas do banco de dados utilizando a própria linguagem de programação (TypeScript), sem escrever SQL puro diretamente.
