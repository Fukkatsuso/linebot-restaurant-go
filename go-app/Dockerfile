# base
FROM golang:1.27.5-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS base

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

RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /go/bin/server

# release
# シェルやパッケージマネージャを含まない非root実行のイメージ(CA証明書は同梱されている)
FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5 AS release

COPY --from=builder /go/bin/server /server

USER nonroot:nonroot

ENTRYPOINT [ "/server" ]
