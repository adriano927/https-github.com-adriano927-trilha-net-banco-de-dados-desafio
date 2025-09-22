# https-github.com-adriano927-trilha-net-banco-de-dados-desafio
O banco de dados apresentado armazena informações sobre filmes, atores, gêneros e os papéis que cada ator desempenhou em determinado filme. Para explorar esses dados e gerar análises, foram elaboradas 12 consultas SQL, cada uma retornando um tipo de informação diferente.

-- ============================================================
-- CONSULTAS SQL - BANCO DE DADOS DE FILMES
-- ============================================================

-- 1. Listar todos os filmes com seu ano e duração
SELECT Nome, Ano, Duracao
FROM Filmes;

-- 2. Listar todos os atores (nome completo) e gênero
SELECT PrimeiroNome + ' ' + UltimoNome AS NomeCompleto, Genero
FROM Atores;

-- 3. Listar os filmes e seus gêneros
SELECT f.Nome AS Filme, g.Genero
FROM Filmes f
JOIN FilmesGenero fg ON f.Id = fg.IdFilme
JOIN Generos g ON fg.IdGenero = g.Id;

-- 4. Listar todos os atores que participaram de cada filme
SELECT f.Nome AS Filme, a.PrimeiroNome + ' ' + a.UltimoNome AS Ator
FROM ElencoFilme ef
JOIN Filmes f ON ef.IdFilme = f.Id
JOIN Atores a ON ef.IdAtor = a.Id;

-- 5. Contar quantos filmes cada ator participou
SELECT a.PrimeiroNome + ' ' + a.UltimoNome AS Ator, COUNT(*) AS QtdeFilmes
FROM ElencoFilme ef
JOIN Atores a ON ef.IdAtor = a.Id
GROUP BY a.PrimeiroNome, a.UltimoNome
ORDER BY QtdeFilmes DESC;

-- 6. Contar quantos atores participaram de cada filme
SELECT f.Nome AS Filme, COUNT(*) AS QtdeAtores
FROM ElencoFilme ef
JOIN Filmes f ON ef.IdFilme = f.Id
GROUP BY f.Nome
ORDER BY QtdeAtores DESC;

-- 7. Filmes lançados após 2010
SELECT Nome, Ano
FROM Filmes
WHERE Ano > 2010
ORDER BY Ano DESC;

-- 8. Atores que interpretaram um papel específico (ex: "Protagonista")
SELECT a.PrimeiroNome + ' ' + a.UltimoNome AS Ator, f.Nome AS Filme
FROM ElencoFilme ef
JOIN Atores a ON ef.IdAtor = a.Id
JOIN Filmes f ON ef.IdFilme = f.Id
WHERE ef.Papel = 'Protagonista';

-- 9. Filmes com duração superior a 120 minutos
SELECT Nome, Duracao
FROM Filmes
WHERE Duracao > 120
ORDER BY Duracao DESC;

-- 10. Listar todos os gêneros disponíveis
SELECT Genero
FROM Generos;

-- 11. Listar atores do gênero feminino
SELECT PrimeiroNome + ' ' + UltimoNome AS Nome
FROM Atores
WHERE Genero = 'F';

-- 12. Top 5 filmes mais recentes
SELECT TOP 5 Nome, Ano
FROM Filmes
ORDER BY Ano DESC;

O presente banco de dados foi projetado para o armazenamento e gerenciamento de informações relacionadas a filmes, atores, gêneros e papéis desempenhados no contexto cinematográfico. A partir desse modelo, foi desenvolvido um conjunto de doze consultas em SQL, com o objetivo de possibilitar diferentes tipos de análises sobre os dados disponíveis.

As consultas foram elaboradas de forma a contemplar aspectos diversos do banco. Inicialmente, apresentam-se listagens básicas, como a relação de todos os filmes com seus respectivos anos e durações, bem como a listagem completa dos atores cadastrados, contendo nome e gênero. Em seguida, são realizadas junções entre tabelas, possibilitando, por exemplo, a associação de filmes aos seus gêneros e a identificação de quais atores participaram de cada produção.

Além disso, consultas que envolvem funções de agregação foram aplicadas para mensurar informações relevantes, como a contagem de filmes por ator e o número de atores por filme. Também foram implementados filtros temporais e de atributos, permitindo analisar produções lançadas após determinado ano, identificar filmes com duração superior a dois horas, ou ainda destacar apenas atores de gênero feminino.

Por fim, a seleção dos filmes mais recentes e a busca de atores em papéis específicos (como o de protagonista) ampliam a capacidade de análise, trazendo informações mais direcionadas. Dessa forma, o conjunto de consultas elaboradas oferece uma visão abrangente e detalhada sobre o banco de dados, atendendo tanto a demandas de consulta básica quanto a análises mais complexas, reforçando a importância do uso da linguagem SQL como ferramenta de extração e interpretação de dados.
