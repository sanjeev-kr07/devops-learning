# Day 3 - Networking (Basics)
- What happens when you type a URL? (10 min)

This is a classic interview question. Learn it in these 6 steps:

- DNS lookup: the browser asks DNS for the IP address of example.com.
- Connect: it opens a TCP connection to that IP on port 443, for HTTPS.
- TLS handshake: browser and server agree on encryption. That's the lock icon.
- HTTP request: the browser sends GET /.
- Response: the server replies with status 200 and the HTML.
- Render: the browser draws the page, then fetches images, CSS and JS the same way.