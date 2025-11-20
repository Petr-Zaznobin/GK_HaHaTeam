# Используем Python 3.11 slim образ
FROM python:3.11-slim

# Устанавливаем git и системные зависимости
RUN apt-get update && apt-get install -y git build-essential && rm -rf /var/lib/apt/lists/*

# Рабочая директория
WORKDIR /app

# Клонируем репозиторий с OCR клиентом в нужную папку
RUN git clone https://github.com/yandex-cloud-examples/yc-vision-ocr-recognizer.git /app/yc-vision-ocr-recognizer

# Копируем ваши требования и устанавливаем зависимости
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Копируем остальной ваш код
COPY . .

# Устанавливаем переменные окружения по умолчанию, если хотите
ENV QDRANT_HOST=qdrant
ENV QDRANT_PORT=6333

# Указываем команду запуска основного скрипта
CMD ["python", "init.py"]
