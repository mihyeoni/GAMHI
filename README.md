# 라이브러리설치 
# pip install requests pymysql

import requests
import pymysql

# API 요청
url = "여기에 url 적기"
params = {
    "serviceKey": "여기 칸에 온통청년 인증키 적기",
    "page": 1,
    "display": 10
}

response = requests.get(url, params=params)
data = response.json()

# DB 연결
conn = pymysql.connect(
    host='localhost',
    user='root',
    password='비밀번호',
    database='youth_policy'
)

cursor = conn.cursor()

# 데이터 삽입
for item in data['result']['youthPolicyList']:
    sql = """
    INSERT INTO policies (policy_name, region, age_info, support_content, url)
    VALUES (%s, %s, %s, %s, %s)
    """

    values = (
        item.get('policyName'),
        item.get('region'),
        item.get('ageInfo'),
        item.get('supportContent'),
        item.get('policyUrl')
    )

    cursor.execute(sql, values)

conn.commit()
conn.close()


# sql 파일 따로 저장 

CREATE DATABASE youth_policy;
USE youth_policy;

CREATE TABLE policies (
    id INT AUTO_INCREMENT PRIMARY KEY,
    policy_name VARCHAR(255),
    region VARCHAR(100),
    age_info VARCHAR(100),
    support_content TEXT,
    url TEXT
);

