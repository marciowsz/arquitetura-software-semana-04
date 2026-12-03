# Semana 04 — Arquitetura da Entrega Local

## 1. Cenário e requisitos

**Premissa a confirmar com o professor.** Adotamos a Entrega Local, plataforma fictícia de delivery em uma cidade. A descrição específica destinada ao grupo não consta nos materiais recebidos. Clientes pedem refeições, restaurantes registram aceite e preparo, entregadores atualizam coleta e entrega. Uma equipe pequena opera o MVP, com orçamento para uma região de nuvem e duas zonas de disponibilidade. Pagamentos ficam a cargo de um provedor externo. Rastreamento por GPS e repasses ficam fora do MVP.

As prioridades usam a [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html) como referência. Os números são metas propostas, a validar antes do lançamento.

| Ordem | Atributo | Meta e verificação | Motivo |
|---|---|---|---|
| 1 | Segurança | Autorização por papel e vínculo com o pedido em todas as operações. Testes negativos entre contas e papéis. Nenhum número de cartão persistido. | Protege clientes, restaurantes e pagamentos. |
| 2 | Confiabilidade | API de pedidos disponível 99,9% por mês, medida por chamadas sintéticas ponta a ponta. Falha de uma zona com RTO ≤ 5 min e RPO = 0 para transações já confirmadas no banco, em teste de failover. | A perda de pedidos confirmados compromete a operação. |
| 3 | Eficiência de desempenho | Consulta de status com p95 ≤ 250 ms no ingresso da API a 100 req/s por 30 min. | Os três perfis consultam status no horário de pico. |
| 4 | Manutenibilidade | Cada módulo expõe uma interface interna. A revisão de dependências deve detectar acesso direto às tabelas de outro módulo e ciclos entre módulos. | A equipe precisa evoluir o produto com baixo custo de coordenação. |

## 2. Documentação e decisões

![Diagrama de componentes da Entrega Local](diagramas/componentes.png)

![Diagrama UML de implantação da Entrega Local](diagramas/implantacao.png)

| Componente | Responsabilidade | Implantação |
|---|---|---|
| App Cliente | Criar pedido e acompanhar status. | Dispositivo do cliente. |
| Painel Restaurante | Consultar pedidos e registrar aceite e preparo. | Navegador do restaurante. |
| App Entregador | Consultar entrega atribuída e registrar coleta e conclusão. | Dispositivo do entregador. |
| Balanceador HTTPS | Terminar TLS público e encaminhar para instâncias saudáveis por HTTPS. | Serviço regional que atende duas zonas. |
| API / Acesso | Identificar o usuário, aplicar papéis e rotear requisições. | Nas duas réplicas do monólito. |
| Pedidos | Controlar transições, verificar vínculo do ator e orquestrar autorização. | Nas duas réplicas do monólito. |
| Pagamentos | Integrar com o provedor, correlacionar a autorização e reconciliar solicitações pendentes. | Nas duas réplicas do monólito. |
| Banco relacional | Persistir estado, chaves de idempotência e evidências de autorização. | Banco gerenciado em sub-redes privadas, primário e standby síncrono em zonas distintas. |
| Provedor de pagamento | Receber dados de cartão diretamente, emitir token e autorizar o valor. | Ambiente externo. |

**Escolha.** Um monólito modular combina uma única unidade de implantação com limites internos de acesso, pedidos e pagamentos. Duas réplicas sem estado permitem atualizar gradualmente e manter tráfego de uma zona durante falha da outra, desde que cada uma suporte a carga de pico. O banco usa endpoint estável e failover gerenciado. O standby síncrono atende o cenário de falha de zona. Backups e restauração testada atendem cenários de perda de dados mais amplos.

**Fluxo.** O cliente obtém um token diretamente no ambiente de pagamento e envia o pedido à API via balanceador. Pedidos grava a intenção pendente e usa Pagamentos para solicitar autorização com uma chave estável. O retorno confirmado libera o pedido para o restaurante. Em timeout, o estado fica pendente até consulta e reconciliação com o provedor pela mesma chave. Repetições reaproveitam a intenção existente. Restaurantes e entregadores só podem avançar pedidos que lhes foram atribuídos.

**Trade-offs.** O banco e o provedor têm limites de capacidade. A réplica do banco melhora disponibilidade, com custo extra e potencial aumento da latência de escrita. Um provedor indisponível pode interromper a autorização de novos pedidos, enquanto acompanhamento e entrega de pedidos já aprovados continuam disponíveis. A meta da API mede o fluxo interno de consulta. O sucesso de pedidos e o atraso de pagamentos pendentes têm monitoração própria.

**Verificação.** Simular falha de zona, repetir a mesma compra após timeout e testar permissões cruzadas. Acompanhar latência, taxa de erros, conexões no banco e idade do pagamento pendente. Reavaliar capacidade com medições antes de particionar serviços.

## 3. Pitch e revisão entre pares

- [Pitch em PDF](apresentacao/pitch-entrega-local.pdf)
- [Roteiro de 12 minutos](apresentacao/roteiro.md)
- [Rubrica de avaliação entre pares](docs/peer-review.md)

## 4. Reflexão

O diagrama de implantação orienta DevOps a configurar redes, réplicas e dependências e a prever o impacto de uma falha de zona. Ele também dá à equipe uma base para dimensionar carga, planejar monitoramento e testar recuperação. A revisão entre pares desenvolve a capacidade de conferir coerência entre requisitos, decisões e diagramas. Uma observação com evidência torna possível discutir padrões e problemas de arquitetura em contextos diferentes e propor uma melhoria verificável.
