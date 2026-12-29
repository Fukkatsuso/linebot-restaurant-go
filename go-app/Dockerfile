# base
FROM golang:1.27.5-alpine AS base

WORKDIR /go/src/github.com/Fukkatsuso/linebot-restaurant-go/go-app

COPY go.mod go.sum ./

RUN go mod download

# dev
FROM base AS dev

RUN go install github.com/air-verse/air@v1.68.0

CMD [ "air" ]

# builder
FROM base AS builder

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -o /go/bin/server

# release
FROM alpine:latest AS release

RUN apk --no-cache add ca-certificates

WORKDIR /app

COPY --from=builder /go/bin/server .

CMD [ "./server" ]
