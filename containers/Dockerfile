# 任意のベースイメージ
FROM python:3.12.11-slim

ENV PYTHONUNBUFFERED=1
ENV PATH="/home/appuser/.local/bin:${PATH}"

# 非 root ユーザー作成
RUN useradd -m appuser

# ワークディレクトリ作成して権限付与
WORKDIR /home/appuser/workspace
RUN chown -R appuser:appuser /home/appuser/workspace

# 以降は非 root ユーザーで実行
USER appuser

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .