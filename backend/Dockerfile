FROM golang:1.22-alpine as BUILDER
WORKDIR /app
COPY go.mod go.sum .
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /myapp .

FROM alpine:latest
COPY --from=BUILDER /myapp /myapp

EXPOSE 8080 
CMD ["/myapp"]
