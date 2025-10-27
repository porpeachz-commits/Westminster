FROM python:3.11-slim

# ตั้ง working directory
WORKDIR /app

# ติดตั้ง dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# คัดลอกโค้ดเข้า container
COPY ./app /app

# คำสั่ง nc
RUN apt-get update && apt-get install -y netcat-traditional && apt-get clean

EXPOSE 8000