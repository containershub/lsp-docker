FROM golang:1.27-alpine

RUN go install golang.org/x/tools/gopls@latest

WORKDIR /app

ENTRYPOINT ["gopls"]
