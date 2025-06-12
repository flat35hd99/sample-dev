.PHONY: proto
proto:
	protoc \
		--go_out=. \
		--go_opt=paths=source_relative \
		--go-grpc_out=. \
		--go-grpc_opt=paths=source_relative \
		helloworld/helloworld.proto

.PHONY: build.server build.client build
build.server:
	go build -o bin/server ./server

build.client:
	go build -o bin/client ./client

build: build.server build.client
