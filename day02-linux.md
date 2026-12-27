# Day 2: Linux service

## webapp.service
```ini
[Unit]
Description=My first web app

[Service]
User=webapp
ExecStart=/usr/bin/python3 /opt/webapp/app.py
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

## app.py
```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"OK\n")

HTTPServer(("127.0.0.1", 8080), Handler).serve_forever()
```

## Problem I fixed
- Error: Permission denied on app.py
- Cause: the file was 600 and owned by root, but the service runs as webapp
- Fix: owner root:webapp and permission 640
- Lesson: "Started" in the log does not mean the app is healthy
