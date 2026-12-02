# EX01 Developing a Simple Webserver
## Date:02/12/2026

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

Step 1: Description

To develop a simple web server using Python to serve HTML pages and display the list of protocols in the TCP/IP Protocol Suite.

Step 2: Objectives
1. To understand web server concepts.
2. To serve HTML pages using Python.
3. To learn TCP/IP protocols.
Step 3: Technologies Used
1. Python
2. HTML
3. TCP/IP Protocol Suite
Step 4: TCP/IP Protocols
1. HTTP
2. HTTPS
3. FTP
4. SMTP
5. DNS
6. DHCP
7. TCP
8. UDP
9. IP
10. ICMP
Step 5: Expected Output

A webpage displaying HTML content and the list of TCP/IP protocols.
## PROGRAM:

from http.server import HTTPServer, BaseHTTPRequestHandler

class MyServer(BaseHTTPRequestHandler):

    def do_GET(self):
        html = """
        <html>
        <head>
            <title>TCP/IP Protocol Suite</title>
        </head>
        <body>
            <h1>Simple Web Server</h1>
            <h2>TCP/IP Protocol Suite</h2>

            <h3>Application Layer</h3>
            <p>HTTP, HTTPS, FTP, SMTP, DNS, DHCP</p>

            <h3>Transport Layer</h3>
            <p>TCP, UDP</p>

            <h3>Internet Layer</h3>
            <p>IP, ICMP, IGMP</p>

            <h3>Network Access Layer</h3>
            <p>Ethernet, Wi-Fi</p>
        </body>
        </html>
        """

        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()
        self.wfile.write(html.encode())

server = HTTPServer(("localhost", 8000), MyServer)

print("Server running at http://localhost:8000")

server.serve_forever()


## OUTPUT:
1. Python Terminal Output
Server running at http://localhost:8000


2. Browser Output
http://localhost:8000


Simple Web Server
TCP/IP Protocol Suite
Application Layer
HTTP, HTTPS, FTP, SMTP, DNS, DHCP
Transport Layer
TCP, UDP
Internet Layer
IP, ICMP, IGMP
Network Access Layer
Ethernet, Wi-Fi

## RESULT:
The program for implementing simple webserver is executed successfully.
