-- 1. Создание базы данных
USE master;
GO

IF EXISTS (SELECT name FROM sys.databases WHERE name = 'QualityControlDB')
BEGIN
    ALTER DATABASE DefectTracker SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE DefectTracker;
END
GO

CREATE DATABASE DefectTracker;
GO

USE DefectTracker;
GO

-- 2. Создание таблицы Изделия
CREATE TABLE Изделия (
    id INT IDENTITY(1,1) PRIMARY KEY,
    название NVARCHAR(100) NOT NULL,
    номер_партии NVARCHAR(50),
    дата_производства DATE
);
GO

-- 3. Создание таблицы Сотрудники
CREATE TABLE Сотрудники (
    id INT IDENTITY(1,1) PRIMARY KEY,
    ФИО NVARCHAR(100) NOT NULL,
    должность NVARCHAR(50),
    цех NVARCHAR(50)
);
GO

-- 4. Создание таблицы Типы_брака
CREATE TABLE Типы_брака (
    id INT IDENTITY(1,1) PRIMARY KEY,
    название NVARCHAR(100) NOT NULL,
    критичность NVARCHAR(20)
);
GO

-- 5. Создание таблицы Записи_о_браке
CREATE TABLE Записи_о_браке (
    id INT IDENTITY(1,1) PRIMARY KEY,
    id_изделия INT NOT NULL,
    id_типа_брака INT NOT NULL,
    id_сотрудника INT NOT NULL,
    количество INT NOT NULL,
    дата_обнаружения DATE NOT NULL,
    статус NVARCHAR(50) NOT NULL,
    комментарий NVARCHAR(500),
    
    CONSTRAINT FK_Изделия FOREIGN KEY (id_изделия) REFERENCES Изделия(id),
    CONSTRAINT FK_Типы_брака FOREIGN KEY (id_типа_брака) REFERENCES Типы_брака(id),
    CONSTRAINT FK_Сотрудники FOREIGN KEY (id_сотрудника) REFERENCES Сотрудники(id)
);
GO

-- 6. Заполнение таблицы Изделия (примеры для АПЗ)
INSERT INTO Изделия (название, номер_партии, дата_производства)
VALUES
    ('Блок управления МК-152', 'АПЗ-2023-001', '2023-05-15'),
    ('Датчик давления ДП-04', 'АПЗ-2023-042', '2023-06-22'),
    ('Регулятор температуры РТ-7', 'АПЗ-2023-103', '2023-07-10'),
    ('Контроллер КЛ-120', 'АПЗ-2023-155', '2023-08-05'),
    ('Преобразователь сигналов ПС-81', 'АПЗ-2023-201', '2023-09-18');
GO

-- 7. Заполнение таблицы Сотрудники (примеры для АПЗ)
INSERT INTO Сотрудники (ФИО, должность, цех)
VALUES
    ('Иванов Сергей Петрович', 'Сборщик', 'Цех №3'),
    ('Петрова Анна Михайловна', 'Контролер ОТК', 'ОТК'),
    ('Сидоров Алексей Владимирович', 'Наладчик', 'Цех №5'),
    ('Кузнецова Елена Викторовна', 'Технолог', 'Технический отдел'),
    ('Морозов Дмитрий Игоревич', 'Инженер', 'Цех №2');
GO

-- 8. Заполнение таблицы Типы_брака
INSERT INTO Типы_брака (название, критичность)
VALUES
    ('Несоответствие параметров', 'Высокая'),
    ('Механическое повреждение', 'Средняя'),
    ('Дефект пайки', 'Высокая'),
    ('Нарушение изоляции', 'Критическая'),
    ('Несоответствие маркировки', 'Низкая');
GO
