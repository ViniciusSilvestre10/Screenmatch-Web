# ScreenMatch - Catálogo de Séries

O **ScreenMatch** é uma aplicação Java Spring Boot desenvolvida para gerenciar e visualizar informações sobre séries de TV. O projeto foca na construção de uma API REST robusta, integrando buscas no banco de dados com a lógica de negócios em Java.

## 🚀 O que aprendemos neste módulo
Durante o desenvolvimento desta etapa do projeto, focamos em conceitos fundamentais para o mercado de trabalho:

*   **Trabalho Incremental:** A aplicação foi construída passo a passo, identificando requisitos conforme a necessidade de integração entre o Front-end e o Back-end.
*   **Parâmetros Dinâmicos:** Utilizamos a anotação `@PathVariable` para capturar dados diretamente da URL (como IDs e números de temporadas), permitindo rotas dinâmicas e limpas.
*   **Streams vs. Banco de Dados:** Analisamos quando é melhor filtrar dados usando a API de Streams do Java ou deixar o trabalho pesado para as consultas JPQL no banco de dados.
*   **Testes e Validação:** Entendemos que testar exaustivamente com registros diferentes é a única forma de garantir que as queries e filtros estão retornando exatamente o que o usuário precisa.

## 🛠️ Tecnologias Utilizadas
*   **Java 17+**
*   **Spring Framework** (Spring Boot, Spring Data JPA, Spring Web)
*   **PostgreSQL** (ou banco de dados de sua preferência)
*   **Maven** para gerenciamento de dependências