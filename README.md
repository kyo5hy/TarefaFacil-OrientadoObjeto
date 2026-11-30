# 🚀 TarefaFácil: Aplicando os Pilares da POO em Java

Um sistema de gerenciamento de tarefas desenvolvido em Java puro, estruturado para demonstrar na prática os 4 pilares da Programação Orientada a Objetos (Abstração, Encapsulamento, Herança e Polimorfismo) operando em conjunto.

---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido com foco acadêmico para ilustrar como a Programação Orientada a Objetos resolve problemas do mundo real. O **TarefaFácil** não é apenas um gerenciador de tarefas comum; ele utiliza a POO para garantir que regras de negócios específicas (como o cálculo de urgência de uma tarefa de trabalho vs. uma tarefa pessoal) sejam tratadas de forma dinâmica e segura.

Além de prover a base estrutural com classes e objetos, o projeto inclui o uso de Enums para controle de estado, sobrecarga de construtores e a aplicação do Polimorfismo para evitar estruturas condicionais complexas (`if/else`), tornando o sistema escalável.

---

## ✨ Funcionalidades

* 🧩 **Abstração (O Molde):** Uso da classe abstrata `Tarefa` para definir o contrato base que todas as tarefas do sistema devem seguir, impossibilitando a criação de uma "tarefa genérica".
* 🛡️ **Encapsulamento (A Proteção):** Proteção rigorosa de atributos (como o `status` da tarefa) utilizando modificadores `private` e acesso controlado via `getters` e `setters`.
* 🧬 **Herança (O Reaproveitamento):** Classes filhas como `TarefaPessoal`, `TarefaTrabalho` e `Lembrete` herdando atributos e comportamentos da classe mãe, reduzindo a duplicação de código.
* 🎭 **Polimorfismo (A Transformação):** O método `calcularUrgencia()` responde de maneira única dependendo do tipo da tarefa instanciada (ex: tarefas de trabalho multiplicam a prioridade pelo tamanho do projeto).
* 🚦 **Controle de Estado:** Utilização de `Enums` (`Status.java` e `Prioridade.java`) para restringir valores e evitar dados inválidos.

---

## 🛠️ Tecnologias e Ferramentas

* **Linguagem:** Java (JDK 8 ou superior)
* **Paradigma:** Programação Orientada a Objetos (POO)
* **Ambiente de Desenvolvimento:** Visual Studio Code / IntelliJ IDEA / Eclipse
* **Execução:** Terminal / Prompt de Comando

---

## 📂 Organização do Projeto

A estrutura de arquivos foi dividida para separar claramente as responsabilidades de cada entidade do sistema:

```text
tarefafacil/
├── Tarefa.java           # Classe Abstrata (Superclasse)
├── TarefaPessoal.java    # Classe Filha (Herda de Tarefa)
├── TarefaTrabalho.java   # Classe Filha (Herda de Tarefa)
├── Lembrete.java         # Subclasse de TarefaPessoal
├── Projeto.java          # Classe auxiliar associada à TarefaTrabalho
├── Usuario.java          # Classe que representa o dono das tarefas
├── Status.java           # Enum (PENDENTE, EM_ANDAMENTO, CONCLUIDA)
├── Prioridade.java       # Enum (BAIXA, MEDIA, ALTA)
├── Main.java             # Ponto de entrada (Testes e Execução)
└── README.md             # Documentação do projeto
