CREATE TABLE jogadores (
    id_jogador SERIAL PRIMARY KEY,
    nickname VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    senha VARCHAR(100) NOT NULL,
    ativo BOOLEAN NOT NULL DEFAULT TRUE
);


CREATE TABLE modalidades (
    id_modalidade SERIAL PRIMARY KEY,
    nome VARCHAR(50) NOT NULL UNIQUE,
    genero VARCHAR(50) NOT NULL
);


CREATE TABLE partidas (
    id_partida SERIAL PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    data_partida TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'Agendada',
    data_criacao TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    id_jogador INT NOT NULL,
    id_modalidade INT NOT NULL,
    CONSTRAINT fk_partida_jogador FOREIGN KEY (id_jogador) REFERENCES jogadores(id_jogador),
    CONSTRAINT fk_partida_modalidade FOREIGN KEY (id_modalidade) REFERENCES modalidades(id_modalidade),
    CONSTRAINT chk_status_partida CHECK (status IN ('Agendada', 'Em Andamento', 'Finalizada', 'Cancelada'))
);



CREATE TABLE historico_partidas (
    id_historico SERIAL PRIMARY KEY,
    id_partida INT NOT NULL,
    descricao VARCHAR(255) NOT NULL,
    data_registro TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_historico_partida FOREIGN KEY (id_partida) REFERENCES partidas(id_partida)
);




CREATE OR REPLACE FUNCTION fn_validar_partida()
RETURNS TRIGGER AS $$
DECLARE
    v_jogador_ativo BOOLEAN;
BEGIN
    SELECT ativo INTO v_jogador_ativo
    FROM jogadores
    WHERE id_jogador = NEW.id_jogador;

    IF v_jogador_ativo IS NULL OR v_jogador_ativo = FALSE THEN
        RAISE EXCEPTION 'Operação bloqueada: O jogador informado está inativo ou banido.';
    END IF;

    NEW.data_criacao := CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validar_partida
BEFORE INSERT ON partidas
FOR EACH ROW
EXECUTE FUNCTION fn_validar_partida();

CREATE OR REPLACE FUNCTION fn_registrar_historico_partida()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO historico_partidas (id_partida, descricao, data_registro)
    VALUES (
        NEW.id_partida,
        'Partida "' || NEW.titulo || '" criada com status: ' || NEW.status,
        CURRENT_TIMESTAMP
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_log_historico_partida
AFTER INSERT ON partidas
FOR EACH ROW
EXECUTE FUNCTION fn_registrar_historico_partida();



INSERT INTO jogadores (nickname, email, senha, ativo) VALUES
('PhMachadinho51', 'phmachado@games.com', '122333444455555', TRUE),
('TNT_Gamer', 'mateusroblox@games.com', 'tntbonzao123', TRUE),
('Alemaodiver', 'yurigay@games.com', 'sougay321', TRUE),
('predo456', 'pedro@games.com', 'bb.lv', FALSE);


INSERT INTO modalidades (nome, genero) VALUES
('Counter-Strike 2', 'FPS Tático'),
('OverWatch 2', 'FPS'),
('Fortnite', 'Battle Royale');


INSERT INTO partidas (titulo, data_partida, status, id_jogador, id_modalidade) VALUES
('Final Nacional CS2', CURRENT_TIMESTAMP + INTERVAL '5 days', 'Agendada', 1, 1),
('Semifinal OverWatch 2 Legends', CURRENT_TIMESTAMP + INTERVAL '2 days', 'Agendada', 2, 2),
('FNCS Finals', CURRENT_TIMESTAMP + INTERVAL '10 days', 'Agendada', 3, 3);


CREATE OR REPLACE VIEW vw_painel_principal AS
SELECT 
    j.nickname AS nickname_jogador,
    p.titulo AS titulo_partida,
    m.nome AS modalidade,
    p.data_partida,
    p.status
FROM partidas p
INNER JOIN jogadores j ON p.id_jogador = j.id_jogador
INNER JOIN modalidades m ON p.id_modalidade = m.id_modalidade;


CREATE OR REPLACE VIEW vw_cronograma_partidas AS
SELECT 
    p.status,
    (p.data_partida::DATE - CURRENT_DATE) AS dias_restantes,
    j.nickname AS jogador_responsavel,
    p.data_partida
FROM partidas p
INNER JOIN jogadores j ON p.id_jogador = j.id_jogador
ORDER BY p.data_partida ASC;



CREATE OR REPLACE FUNCTION fn_buscar_jogadores(p_termo VARCHAR)
RETURNS TABLE (
    id_jogador INT,
    nickname VARCHAR,
    email VARCHAR,
    ativo BOOLEAN
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        j.id_jogador,
        j.nickname,
        j.email,
        j.ativo
    FROM jogadores j
    WHERE j.nickname ILIKE '%' || p_termo || '%'
       OR j.email ILIKE '%' || p_termo || '%';
END;
$$ LANGUAGE plpgsql;



SELECT * FROM vw_painel_principal;


SELECT * FROM vw_cronograma_partidas;


SELECT * FROM historico_partidas;


SELECT * FROM fn_buscar_jogadores('TNT_Gamer');


INSERT INTO partidas (titulo, data_partida, status, id_jogador, id_modalidade)
VALUES ('Partida Inválida', CURRENT_TIMESTAMP + INTERVAL '3 days', 'Agendada', 4, 1);
