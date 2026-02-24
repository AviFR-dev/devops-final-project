FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

FROM python:3.11-slim
RUN useradd -m appuser
WORKDIR /app
COPY --from=builder /root/.local /home/appuser/.local
COPY app.py .
USER appuser
EXPOSE 5000
ENV PATH=/home/appuser/.local/bin:$PATH
CMD ["python", "app.py"]
