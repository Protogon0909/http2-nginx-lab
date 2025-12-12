# Web Lab 4 – HTTP/2 with nginx

This project demonstrates the performance difference between HTTP/1.1 and HTTP/2
using the nginx web server with HTTPS enabled.

## Contents
- nginx configuration (`nginx.conf`)
- Test web page (`lab4/`) with multiple CSS, JS and image resources
- Network screenshots:
  - `http2.jpg`
  - `no_http2.jpg`
- HAR logs:
  - `http2.har`
  - `no_http2.har`

## Notes
- HTTPS is enabled using a self-signed SSL certificate
- HTTP/2 is enabled via nginx configuration
- Testing was performed locally using Chrome DevTools

## Environment
- nginx official Windows build used for local testing