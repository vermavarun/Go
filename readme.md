# Hello API - Go Web Service

A simple RESTful API built with Go that provides a hello endpoint and health check.

## Features

- **Hello Endpoint**: Returns a JSON response with a greeting message and timestamp
- **Health Check**: Provides API health status
- **JSON Responses**: All endpoints return JSON-formatted data
- **Proper HTTP Methods**: Validates request methods
- **Production-Ready**: Includes timeouts and proper error handling

## Prerequisites

Before building and running this application, ensure you have the following installed:

- **Go** (version 1.16 or later)
  - Download from: https://golang.org/dl/
  - Verify installation: `go version`

## Project Structure

```
.
├── api.go          # Main application file
└── README.md       # This file
```

## Build Instructions

### Method 1: Run Without Building

Run the application directly without creating a binary:

```bash
go run api.go
```

### Method 2: Build and Run

#### Step 1: Initialize Go Module (First Time Only)

If you haven't already, initialize a Go module:

```bash
go mod init github.com/vermavarun/go-hello-api
```

#### Step 2: Build the Application

Build a binary executable:

```bash
# Build for your current platform
go build -o hello-api api.go

# Or with optimizations
go build -ldflags="-s -w" -o hello-api api.go
```

#### Step 3: Run the Binary

```bash
# On macOS/Linux
./hello-api

# On Windows
hello-api.exe
```

### Method 3: Cross-Platform Builds

Build for different operating systems:

```bash
# Build for Linux (64-bit)
GOOS=linux GOARCH=amd64 go build -o hello-api-linux api.go

# Build for Windows (64-bit)
GOOS=windows GOARCH=amd64 go build -o hello-api.exe api.go

# Build for macOS (ARM - Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o hello-api-macos-arm api.go

# Build for macOS (Intel)
GOOS=darwin GOARCH=amd64 go build -o hello-api-macos api.go
```

## Running the Application

Once the server starts, you should see output like:

```
2025/11/10 12:00:00 Starting server on http://localhost:8080
2025/11/10 12:00:00 Available endpoints:
2025/11/10 12:00:00   - GET http://localhost:8080/hello
2025/11/10 12:00:00   - GET http://localhost:8080/health
```

## API Endpoints

### 1. Hello Endpoint

**Request:**
```bash
curl http://localhost:8080/hello
```

**Response:**
```json
{
  "message": "Hello, World!",
  "timestamp": "2025-11-10T12:00:00.000000Z"
}
```

### 2. Health Check Endpoint

**Request:**
```bash
curl http://localhost:8080/health
```

**Response:**
```json
{
  "status": "healthy"
}
```

## Testing the API

### Using cURL

```bash
# Test hello endpoint
curl -X GET http://localhost:8080/hello

# Test health endpoint
curl -X GET http://localhost:8080/health

# Test with verbose output
curl -v http://localhost:8080/hello

# Test invalid method (should return 405)
curl -X POST http://localhost:8080/hello
```

### Using HTTPie

```bash
# Install httpie first: brew install httpie (macOS) or pip install httpie

http GET http://localhost:8080/hello
http GET http://localhost:8080/health
```

### Using a Web Browser

Simply open:
- http://localhost:8080/hello
- http://localhost:8080/health

## Configuration

The server runs on port **8080** by default. To change the port, modify the `port` variable in `api.go`:

```go
port := ":3000"  // Change to your desired port
```

## Development Workflow

### 1. Make Code Changes

Edit `api.go` with your preferred text editor or IDE.

### 2. Format Code

```bash
go fmt api.go
```

### 3. Check for Issues

```bash
# Run go vet to find potential issues
go vet api.go

# Install and run golint (optional)
go install golang.org/x/lint/golint@latest
golint api.go
```

### 4. Run the Application

```bash
go run api.go
```

## Deployment

### Running as a Background Service

#### Using nohup (Unix/Linux/macOS)

```bash
nohup ./hello-api > app.log 2>&1 &
```

#### Using systemd (Linux)

Create a service file at `/etc/systemd/system/hello-api.service`:

```ini
[Unit]
Description=Hello API Service
After=network.target

[Service]
Type=simple
User=youruser
WorkingDirectory=/path/to/app
ExecStart=/path/to/hello-api
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl start hello-api
sudo systemctl enable hello-api
```

### Docker Deployment (Optional)

Create a `Dockerfile`:

```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY api.go .
RUN go build -o hello-api api.go

FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/hello-api .
EXPOSE 8080
CMD ["./hello-api"]
```

Build and run:

```bash
docker build -t hello-api .
docker run -p 8080:8080 hello-api
```

## Troubleshooting

### Port Already in Use

If you see "address already in use" error:

```bash
# Find process using port 8080
lsof -i :8080

# Kill the process
kill -9 <PID>
```

### Permission Denied

If you can't execute the binary:

```bash
chmod +x hello-api
```

## Next Steps

- Add more endpoints
- Implement request logging middleware
- Add authentication
- Connect to a database
- Add unit tests
- Implement CORS support
- Add request validation

## License

This project is open source and available for educational purposes.

## Author

Created by Varun Verma
