CREATE TABLE Aluno
	(
	Id int identity,
	Matricula varchar(50) NULL,
	Nome varchar(100) NULL,
	Cpf varchar(14) NULL,
	DataNascimento date NULL,
	Cep varchar(9) NULL,
	Endereco varchar(100) NULL,
	Bairro varchar(50) NULL,
	Cidade varchar(100) NULL,
	Numero int NULL
	)

CREATE TABLE Professor
(
Id int identity,
Nome varchar(100) NULL,
Email varchar(100) NULL,
Disciplina varchar(100) NULL,
)

CREATE TABLE Usuario
(
Id int identity,
Email varchar(50) NULL,
Senha varchar(50) NULL,
)
