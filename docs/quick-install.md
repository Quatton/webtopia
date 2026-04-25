# Quick Install Guide

What you need
- Go 1.26
- `protoc` 
- `buf`

MacOS

```bash
# Install Go
brew install go

# Install protoc
brew install protobuf

# Install buf
brew install bufbuild/buf/buf

# Tools
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
go install connectrpc.com/connect/cmd/protoc-gen-connect-go@latest
```
