# SQL DB 만들기

CREATE DATABASE youth_policy;

USE youth_policy;

#테이블 생성 
CREATE TABLE policies (
    id INT AUTO_INCREMENT PRIMARY KEY,
    policy_name VARCHAR(255),
    region VARCHAR(100),
    age_info VARCHAR(100),
    support_content TEXT,
    url TEXT
);

