FROM python:3.11-slim
WORKDIR /test_docker
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "server2.py"]