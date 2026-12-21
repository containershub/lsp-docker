FROM python:3.15-alpine

RUN pip install --no-cache-dir basedpyright

WORKDIR /app

ENTRYPOINT ["basedpyright-langserver", "--stdio"]
