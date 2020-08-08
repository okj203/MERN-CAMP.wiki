# Database Schema 
## users 
column Name | data Type | details 
------------ | ------------- | -------------
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
accountType | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique

* indexed on username, unique: true
* indexed on email, unique: true
* indexed on session_token, unique: true

## lessons
column Name | data Type | details 
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null, unique
description | string | not null

## reviews
column Name | data Type | details 
------------ | ------------- | -------------
id | integer | not null, primary key
rating | string | not null, unique
description | string | not null
reviewer_id | integer | not null, unique, indexed, foreign key
teacher_id | integer | not null, unique, indexed, foreign key

* **reviewer_id** references **users**
* **teacher_id** references **users**
* indexed on reviewer_id
* indexed on teacher_id

## schedules
column Name | data Type | details 
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null, unique
date | date | not null
time | time | not null
teacher_id | integer | not null | indexed, foreign key
student_id | integer, foreign key

* **teacher_id** references **users**   
* **student_id** references **users**
* indexed on [:teacher_id, :student_id], unique: true