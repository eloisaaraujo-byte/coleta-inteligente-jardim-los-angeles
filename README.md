-- =========================================
-- Banco de Dados: Coleta Inteligente de Resíduos Recicláveis
-- Projeto: Jardim Los Angeles - Campo Grande-MS
-- =========================================

-- Criar banco de dados
CREATE DATABASE IF NOT EXISTS coleta_inteligente;
USE coleta_inteligente;

-- Criar tabela Residencias
CREATE TABLE IF NOT EXISTS Residencias (
    id_residencia INT AUTO_INCREMENT PRIMARY KEY,
    endereco VARCHAR(255) NOT NULL,
    nome_responsavel VARCHAR(100) NOT NULL,
    contato VARCHAR(20)
);

-- Criar tabela Residuos
CREATE TABLE IF NOT EXISTS Residuos (
    id_residuo INT AUTO_INCREMENT PRIMARY KEY,
    tipo VARCHAR(50) NOT NULL,
    descricao VARCHAR(255)
);

-- Criar tabela Coletas
CREATE TABLE IF NOT EXISTS Coletas (
    id_coleta INT AUTO_INCREMENT PRIMARY KEY,
    id_residencia INT NOT NULL,
    id_residuo INT NOT NULL,
    data_hora DATETIME NOT NULL,
    FOREIGN KEY (id_residencia) REFERENCES Residencias(id_residencia) ON DELETE CASCADE,
    FOREIGN KEY (id_residuo) REFERENCES Residuos(id_residuo) ON DELETE CASCADE
);

-- Inserir dados de exemplo na tabela Residencias
INSERT INTO Residencias (endereco, nome_responsavel, contato) VALUES
('Rua das Flores, 123', 'Maria Silva', '67999990001'),
('Av. Brasil, 456', 'João Pereira', '67999990002'),
('Rua Primavera, 789', 'Ana Souza', '67999990003');

-- Inserir dados de exemplo na tabela Residuos
INSERT INTO Residuos (tipo, descricao) VALUES
('Plástico', 'Garrafas e embalagens plásticas'),
('Papel', 'Jornais, revistas e papelão'),
('Vidro', 'Garrafa e vidro de alimentos');

-- Inserir dados de exemplo na tabela Coletas
INSERT INTO Coletas (id_residencia, id_residuo, data_hora) VALUES
(1, 1, '2025-09-16 09:00:00'),
(2, 2, '2025-09-16 10:00:00'),
(3, 3, '2025-09-16 11:00:00'),
(1, 2, '2025-09-17 09:00:00'),
(2, 3, '2025-09-17 10:00:00'),
(3, 1, '2025-09-17 11:00:00');

-- Consultas de teste
SELECT * FROM Residencias;
SELECT * FROM Residuos;
SELECT * FROM Coletas;

