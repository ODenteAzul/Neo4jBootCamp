# Modelagem de Redes Sociais com Neo4j

Projeto desenvolvido como parte da trilha de banco de dados em grafos da DIO. O objetivo é demonstrar, na prática, como a modelagem orientada a grafos endereça de forma mais natural e eficiente os padrões de consulta característicos de redes sociais — cenário onde bancos relacionais apresentam degradação de performance e complexidade de query crescente à medida que a profundidade das relações aumenta.

Os dados foram alterados e ajustados durante os três primeiros desafios, reflatindo na última iteração em uma estrutura que se assemelha a uma rede social e suas interações nativas.

---

## Por que Grafos?

A escolha por um banco de dados orientado a grafos não é estética. Ela reflete uma decisão arquitetural baseada na natureza dos dados e nos padrões de acesso exigidos.

### O problema com o modelo relacional em redes sociais

Em um banco relacional, relacionamentos entre entidades são representados por chaves estrangeiras e resolvidos em tempo de execução via `JOIN`. Para um grafo social com `N` níveis de profundidade (amigos de amigos de amigos), o custo cresce de forma combinatória:

```sql
-- Amigos de 2º grau em SQL: já exige dois JOINs e um self-join
SELECT DISTINCT u3.nome
FROM usuarios u1
JOIN seguidores s1 ON u1.id = s1.seguidor_id
JOIN seguidores s2 ON s1.seguido_id = s2.seguidor_id
JOIN usuarios u3  ON s2.seguido_id = u3.id
WHERE u1.nome = 'Ana'
  AND u3.id != u1.id;
```

Para 3º grau, são necessários mais dois `JOIN`. O banco precisa materializar produtos cartesianos e descartá-los na filtragem — operação ineficiente independentemente de indexação.

### A vantagem nativa do grafo

O Neo4j armazena relacionamentos como cidadãos de primeira classe: cada nó mantém ponteiros diretos para seus vizinhos. A travessia não exige varredura de tabela nem produto cartesiano — ela segue ponteiros em memória.

```cypher
-- Amigos de 2º grau em Cypher: mesma semântica, qualquer profundidade
MATCH (p:Person {name: 'Ana'})-[:FOLLOWS*2]->(segundo_grau)
WHERE segundo_grau <> p
RETURN DISTINCT segundo_grau.name
```

A notação `*2` pode ser substituída por `*1..3` para qualquer intervalo de profundidade sem alterar a complexidade do código. O custo de cada hop adicional é proporcional ao grau médio dos nós, não ao tamanho total do dataset.

### Comparativo objetivo

| Dimensão | Relacional (PostgreSQL) | Grafo (Neo4j) |
|---|---|---|
| Relacionamentos N graus | N JOINs, custo exponencial | Travessia por ponteiros, custo local |
| Caminho mais curto | Requer CTE recursiva ou stored procedure | Algoritmo nativo (shortestPath) |
| Detecção de comunidades | Fora do escopo nativo | GDS Library integrada |
| Flexibilidade de schema | Migrations para novas propriedades | Schema flexível por nó |
| Leitura de entidade isolada | Excelente (primary key lookup) | Comparável |
| Queries analíticas agregadas | Superior (column-store + window functions) | Menor eficiência |

O modelo relacional não é inferior — ele é inadequado para esse padrão de acesso específico. Para relatórios analíticos agregados sobre grandes volumes, o paradigma relacional (ou colunar) continua sendo a escolha correta.

---

## Modelo do Grafo

### Labels e Propriedades

**Nó: `Person`**
| Propriedade | Tipo | Descrição |
|---|---|---|
| `id` | String | Identificador único |
| `name` | String | Nome do usuário |
| `age` | Integer | Idade |
| `city` | String | Cidade de residência |
| `joinedAt` | Date | Data de entrada na rede |

**Nó: `Interest`**
| Propriedade | Tipo | Descrição |
|---|---|---|
| `name` | String | Nome do interesse/tópico |
| `category` | String | Categoria (Technology, Sports, etc.) |

**Relacionamentos**

| Relacionamento | De | Para | Propriedades |
|---|---|---|---|
| `FOLLOWS` | Person | Person | `since` (Date) |
| `FRIENDS_WITH` | Person | Person | `since` (Date), `strength` (Float 0–1) |
| `INTERESTED_IN` | Person | Interest | `level` (String: casual/active/expert) |

### Visualização do Schema

O schema pode ser visualizado diretamente no Neo4j Browser com:

```cypher
CALL db.schema.visualization()
```

> Recomenda-se incluir aqui o print exportado do comando acima ou da visualização gerada no Arrows.app.

---

## Dataset Sintético e Scripts de Carga

Os dados foram gerados inteiramente via Cypher, sem dependência de fonte externa. Essa abordagem é adequada para validação de modelo e demonstração de padrões de consulta.

### 1. Criação dos nós `Person`

```cypher
// Criação de usuários sintéticos com propriedades representativas
CREATE
  (ana:Person    {id: 'u01', name: 'Ana Lima',      age: 29, city: 'São Paulo',    joinedAt: date('2021-03-15')}),
  (bruno:Person  {id: 'u02', name: 'Bruno Souza',   age: 34, city: 'Campinas',     joinedAt: date('2020-08-01')}),
  (carla:Person  {id: 'u03', name: 'Carla Mendes',  age: 27, city: 'São Paulo',    joinedAt: date('2022-01-10')}),
  (diego:Person  {id: 'u04', name: 'Diego Ramos',   age: 31, city: 'Belo Horizonte',joinedAt: date('2019-11-20')}),
  (eva:Person    {id: 'u05', name: 'Eva Costa',     age: 25, city: 'Rio de Janeiro',joinedAt: date('2023-02-28')}),
  (fabio:Person  {id: 'u06', name: 'Fabio Torres',  age: 38, city: 'Campinas',     joinedAt: date('2018-05-05')}),
  (gia:Person    {id: 'u07', name: 'Gia Nakamura',  age: 22, city: 'São Paulo',    joinedAt: date('2023-07-14')}),
  (hugo:Person   {id: 'u08', name: 'Hugo Ferreira', age: 45, city: 'Curitiba',     joinedAt: date('2017-09-09')}),
  (iris:Person   {id: 'u09', name: 'Iris Barbosa',  age: 30, city: 'Campinas',     joinedAt: date('2021-12-01')}),
  (joao:Person   {id: 'u10', name: 'João Alves',    age: 33, city: 'Belo Horizonte',joinedAt: date('2020-04-17')})
```

### 2. Criação dos nós `Interest`

```cypher
// Interesses categorizados
CREATE
  (tech:Interest      {name: 'Technology',    category: 'Tech'}),
  (datascience:Interest {name: 'Data Science', category: 'Tech'}),
  (music:Interest     {name: 'Music',          category: 'Arts'}),
  (sports:Interest    {name: 'Sports',         category: 'Lifestyle'}),
  (travel:Interest    {name: 'Travel',         category: 'Lifestyle'}),
  (cooking:Interest   {name: 'Cooking',        category: 'Lifestyle'})
```

### 3. Criação dos relacionamentos

```cypher
// Relacionamentos de seguimento (direcionados)
MATCH
  (ana:Person {id:'u01'}), (bruno:Person {id:'u02'}),
  (carla:Person {id:'u03'}), (diego:Person {id:'u04'}),
  (eva:Person {id:'u05'}), (fabio:Person {id:'u06'}),
  (gia:Person {id:'u07'}), (hugo:Person {id:'u08'}),
  (iris:Person {id:'u09'}), (joao:Person {id:'u10'})

CREATE
  (ana)-[:FOLLOWS    {since: date('2021-04-01')}]->(bruno),
  (ana)-[:FOLLOWS    {since: date('2021-05-10')}]->(carla),
  (bruno)-[:FOLLOWS  {since: date('2020-09-01')}]->(ana),
  (bruno)-[:FOLLOWS  {since: date('2021-01-15')}]->(diego),
  (carla)-[:FOLLOWS  {since: date('2022-02-01')}]->(eva),
  (carla)-[:FOLLOWS  {since: date('2022-03-20')}]->(gia),
  (diego)-[:FOLLOWS  {since: date('2020-01-10')}]->(hugo),
  (eva)-[:FOLLOWS    {since: date('2023-03-05')}]->(iris),
  (fabio)-[:FOLLOWS  {since: date('2018-06-01')}]->(hugo),
  (fabio)-[:FOLLOWS  {since: date('2019-02-14')}]->(joao),
  (hugo)-[:FOLLOWS   {since: date('2018-01-01')}]->(joao),
  (iris)-[:FOLLOWS   {since: date('2022-01-01')}]->(ana),
  (joao)-[:FOLLOWS   {since: date('2021-07-07')}]->(carla),
  (gia)-[:FOLLOWS    {since: date('2023-08-01')}]->(datascience) // erro intencional omitido — ver troubleshooting
```

```cypher
// Amizades mútuas (não-direcionadas, modeladas como bidirecionais por convenção)
MATCH
  (ana:Person {id:'u01'}), (bruno:Person {id:'u02'}),
  (fabio:Person {id:'u06'}), (hugo:Person {id:'u08'}),
  (joao:Person {id:'u10'}), (iris:Person {id:'u09'})

CREATE
  (ana)-[:FRIENDS_WITH   {since: date('2021-06-01'), strength: 0.9}]->(bruno),
  (bruno)-[:FRIENDS_WITH {since: date('2021-06-01'), strength: 0.9}]->(ana),
  (fabio)-[:FRIENDS_WITH {since: date('2019-01-01'), strength: 0.75}]->(hugo),
  (hugo)-[:FRIENDS_WITH  {since: date('2019-01-01'), strength: 0.75}]->(fabio),
  (iris)-[:FRIENDS_WITH  {since: date('2022-05-10'), strength: 0.6}]->(joao),
  (joao)-[:FRIENDS_WITH  {since: date('2022-05-10'), strength: 0.6}]->(iris)
```

```cypher
// Interesses dos usuários
MATCH
  (ana:Person {id:'u01'}),  (bruno:Person {id:'u02'}),
  (carla:Person {id:'u03'}),(diego:Person {id:'u04'}),
  (eva:Person {id:'u05'}),  (fabio:Person {id:'u06'}),
  (hugo:Person {id:'u08'}), (iris:Person {id:'u09'}),
  (joao:Person {id:'u10'}), (gia:Person {id:'u07'}),
  (datascience:Interest {name:'Data Science'}),
  (tech:Interest {name:'Technology'}),
  (music:Interest {name:'Music'}),
  (sports:Interest {name:'Sports'}),
  (travel:Interest {name:'Travel'}),
  (cooking:Interest {name:'Cooking'})

CREATE
  (ana)-[:INTERESTED_IN   {level: 'expert'}]->(datascience),
  (ana)-[:INTERESTED_IN   {level: 'active'}]->(travel),
  (bruno)-[:INTERESTED_IN {level: 'active'}]->(tech),
  (bruno)-[:INTERESTED_IN {level: 'casual'}]->(sports),
  (carla)-[:INTERESTED_IN {level: 'expert'}]->(music),
  (carla)-[:INTERESTED_IN {level: 'active'}]->(cooking),
  (diego)-[:INTERESTED_IN {level: 'active'}]->(datascience),
  (eva)-[:INTERESTED_IN   {level: 'casual'}]->(travel),
  (fabio)-[:INTERESTED_IN {level: 'expert'}]->(tech),
  (hugo)-[:INTERESTED_IN  {level: 'expert'}]->(datascience),
  (iris)-[:INTERESTED_IN  {level: 'active'}]->(music),
  (joao)-[:INTERESTED_IN  {level: 'casual'}]->(sports),
  (gia)-[:INTERESTED_IN   {level: 'active'}]->(datascience)
```

---

## Queries de Negócio

As queries abaixo representam perguntas analíticas reais que o modelo responde. Cada uma demonstra uma capacidade que seria significativamente mais custosa de implementar em SQL.

### Q1 — Quem uma pessoa segue que ainda não a segue de volta?

```cypher
// Seguidores unilaterais: relação de influência sem reciprocidade
MATCH (p:Person {name: 'Ana Lima'})-[:FOLLOWS]->(seguido:Person)
WHERE NOT (seguido)-[:FOLLOWS]->(p)
RETURN seguido.name AS seguindo_sem_retorno
```

### Q2 — Amigos em comum entre dois usuários

```cypher
// Interseção de vizinhança — base de sistemas de recomendação de conexão
MATCH (a:Person {name: 'Ana Lima'})-[:FRIENDS_WITH]->(comum)<-[:FRIENDS_WITH]-(b:Person {name: 'Bruno Souza'})
RETURN comum.name AS amigo_em_comum
```

### Q3 — Caminho mais curto entre dois usuários

```cypher
// Distância social entre nós não adjacentes — algoritmo nativo, sem recursão manual
MATCH path = shortestPath(
  (a:Person {name: 'Ana Lima'})-[:FOLLOWS*]-(b:Person {name: 'Hugo Ferreira'})
)
RETURN [n IN nodes(path) | n.name] AS caminho, length(path) AS hops
```

### Q4 — Usuarios com maior numero de seguidores (influencia na rede)

```cypher
// Ranking de influência por grau de entrada
MATCH (p:Person)<-[:FOLLOWS]-(seguidor)
RETURN p.name AS usuario, count(seguidor) AS total_seguidores
ORDER BY total_seguidores DESC
LIMIT 5
```

### Q5 — Recomendacao de conexao: quem voce deveria seguir?

```cypher
// Recomendação baseada em vizinhança de 2º grau — lógica do "pessoas que você talvez conheça"
MATCH (eu:Person {name: 'Ana Lima'})-[:FOLLOWS]->()-[:FOLLOWS]->(sugestao:Person)
WHERE NOT (eu)-[:FOLLOWS]->(sugestao)
  AND sugestao <> eu
RETURN DISTINCT sugestao.name AS recomendacao, count(*) AS conexoes_em_comum
ORDER BY conexoes_em_comum DESC
```

### Q6 — Usuarios agrupados por interesse compartilhado

```cypher
// Identificacao de clusters por topico — base para segmentacao de conteudo
MATCH (p:Person)-[:INTERESTED_IN]->(i:Interest)
WITH i.name AS interesse, collect(p.name) AS usuarios
RETURN interesse, size(usuarios) AS total, usuarios
ORDER BY total DESC
```

### Q7 — Perfis com interesses alinhados que ainda nao se seguem

```cypher
// Potencial de conexao por afinidade de interesse — sem relacionamento existente
MATCH (a:Person)-[:INTERESTED_IN]->(i:Interest)<-[:INTERESTED_IN]-(b:Person)
WHERE a <> b
  AND NOT (a)-[:FOLLOWS]->(b)
  AND NOT (a)-[:FRIENDS_WITH]->(b)
RETURN a.name AS usuario, b.name AS potencial_conexao, collect(i.name) AS interesses_comuns
ORDER BY size(collect(i.name)) DESC
LIMIT 10
```

---

## Evidencias Visuais

![Grafo completo da rede social](./assets/viz1.png)

![Clusters por interesse](./assets/viz2.png)

![Caminho entre usuarios](./assets/viz3.png)

---

## Troubleshooting

Problemas encontrados durante o desenvolvimento e como foram resolvidos. Esta secao documenta decisoes reais, nao apenas o caminho feliz.

**Problema: relacionamentos criados antes dos nos existirem**

Ao executar blocos de `CREATE` em sessoes separadas sem `MATCH` previo, o Neo4j criava nos duplicados em vez de reaproveitar os existentes. Isso resultava em um grafo com multiplicidade incorreta.

Causa: `CREATE` sempre cria novos nos. Para referenciar nos existentes, e obrigatorio usar `MATCH` antes de criar o relacionamento.

Solucao aplicada: todos os blocos de criacao de relacionamento foram precedidos de `MATCH` explicito por `id`, que e propriedade unica por definicao no dataset.

---

**Problema: `shortestPath` retornando null para nos desconectados**

A query retornava resultado vazio quando nao havia caminho possivel entre dois nos, sem mensagem de erro explicita.

Causa: comportamento esperado — o algoritmo retorna `null` quando nao ha caminho. O problema estava na ausencia de relacionamentos suficientes no dataset inicial.

Solucao: adicao de mais arestas `FOLLOWS` para garantir conectividade no grafo de teste, e uso de `OPTIONAL MATCH` quando o comportamento de ausencia de caminho precisa ser tratado explicitamente.

---

**Problema: direcionalidade incorreta em queries de recomendacao**

Queries usando `FRIENDS_WITH` sem especificar direcao retornavam resultados duplicados.

Causa: o relacionamento foi modelado como bidirecional (dois arcos separados por convencao), entao uma query sem direcao o percorria nos dois sentidos.

Solucao: uso de `-[:FRIENDS_WITH]-` (sem seta) combinado com `WHERE id(a) < id(b)` para garantir que cada par apareca apenas uma vez no resultado.

---

## Ambiente e Versoes

| Componente | Versao |
|---|---|
| Neo4j Desktop | 1.6.x |
| Neo4j Database | 5.x |
| Neo4j Bloom | incluso no Desktop |
| Cypher | compativel com Neo4j 5 |

---

## Referencias

- [Neo4j Cypher Manual](https://neo4j.com/docs/cypher-manual/current/)
- [Neo4j Graph Examples — repositorio oficial](https://github.com/neo4j-graph-examples)
- [Property Graph Model — Neo4j Docs](https://neo4j.com/docs/getting-started/graph-database/)
- [Graph Data Science Library](https://neo4j.com/docs/graph-data-science/current/)