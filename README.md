# ASSIGNMENT-5--SQL

-- 1. CREATE DATABASE
CREATE DATABASE employee;
USE employee;

-- 2. CREATE TABLES
-- Departments
create table departments (
department_id int primary key,
department_name varchar(100)
);
-- Location
create table location (
location_id int primary key,
location varchar(30)
);
-- Employees
create table employees (
employee_id int primary key,
employee_name varchar(50),
gender enum("M","F"),
age int ,
hire_date date,
designation varchar(100),
department_id int, foreign key(department_id) references departments(department_id),
location_id int, foreign key(location_id) references location(location_id),
salary decimal(10,2)
);

-- 3. ALTER TABLE
-- Add email
alter table employees add column email varchar(50) ;
-- Modify designation
alter table employees modify column designation varchar(250) ;
-- Drop age column
alter table employees drop column age ;
-- Rename hire_date column to date_of_joining
alter table employees rename column hire_date to date_of_joining;

-- 4. RENAME TABLES
rename table departments to department_info;
rename table location to locations;

-- 5. TRUNCATE TABLE
truncate table employees;

-- 6. DROP TABLE AND DATABASE
drop table employees;
drop database employee;

-- 7. CONSTRAINTS
create database employee;
use employee;

create table departments (
department_id int primary key,
department_name varchar(100) unique not null
);

create table location (
location_id int primary key auto_increment,
location varchar(30) not null unique
);

create table employees (
employee_id int primary key ,
employee_name varchar(50) not null,
gender enum("M","F"),
age int check(age>=18),
hire_date date default(current_date),
designation varchar(100),
department_id int, foreign key(department_id) references departments(department_id),
location_id int, foreign key(location_id) references location(location_id),
salary decimal(10,2)
);
