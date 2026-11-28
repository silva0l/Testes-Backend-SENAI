# Relatório resumido — Atividade 3

Os testes de integração foram executados contra a API de livros com TestServer e Entity Framework Core InMemory, usando um banco isolado por teste. Foram verificados GET da coleção, criação e persistência via POST, busca por identificador existente e inexistente, atualização via PUT e bloqueio de DELETE sem autenticação.

**Resultado:** 7 testes de integração aprovados; 2 testes unitários aprovados após a correção do mock original, que tentava configurar um método não virtual.

O projeto do AVA está baseado em `net5.0`, fora de suporte. A execução usou SDK .NET 8.0.428 com roll-forward para o runtime principal. O ZIP `Atividade3-Testes-Integracao-API.zip` neste repositório inclui o código-fonte completo e o relatório técnico.
