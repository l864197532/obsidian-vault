1. 数据库操作
	1. 创建数据库 CREATE DATABASE IF NOT EXISTS mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
	2. 删除数据库 DROP DATABASE IF EXISTS dbname;
	3. 选择数据库 USE dbname;
	4. 显示所有数据库 SHOW DATABASES;
2. 表操作
	1. 创建表 
		~~~SQL
CREATE TABLE IF NOT EXISTS employees (
id INT UNSIGNED NOT NULL AUTO_INCREMENT, 
name VARCHAR(50) NOT NULL, 
email VARCHAR(100) UNIQUE,
salary DECIMAL(10,2) DEFAULT 0.00,
hire_date DATE NOT NULL, 
department_id INT UNSIGNED,
PRIMARY KEY (id),
INDEX idx_name (name),
INDEX idx_department (department_id),
CONSTRAINT fk_department FOREIGN KEY (department_id) REFERENCES departments(id) ON DELETE SET NULL ) ENGINE=InnoDB CHARSET=utf8mb4;
~~~
	2. 修改表结构
		~~~SQL
	-- 添加列
ALTER TABLE table_name
ADD COLUMN column_name datatype [constraints]
[FIRST|AFTER existing_column];

-- 修改列
ALTER TABLE table_name
MODIFY COLUMN column_name new_datatype [constraints];

-- 重命名列
ALTER TABLE table_name
CHANGE COLUMN old_name new_name datatype [constraints];

-- 删除列
ALTER TABLE table_name
DROP COLUMN column_name;

-- 添加约束
ALTER TABLE table_name
ADD CONSTRAINT constraint_name constraint_definition;

-- 删除约束
ALTER TABLE table_name
DROP CONSTRAINT constraint_name;

-- 重命名表
ALTER TABLE table_name RENAME TO new_name;
-- 或
RENAME TABLE old_name TO new_name;
~~~
	1. 