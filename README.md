# NetScanner

Network scanner web interface based on Nmap XML reports. Supports XML parsing, visualization, and PDF report generation. Built with Django.

## Features

- Upload and parse Nmap XML scan reports
- Web-based network visualization
- PDF report generation with wkhtmltopdf
- Active scanning support with scheduling
- Host/port labeling and notes
- Scan diff comparison (ndiff)
- CVE lookup via CPE strings

## Quick Start

```bash
# Generate login token
python3 token.py

# Place Nmap XML files in /opt/xml directory
nmap -sT -A -oX /opt/xml/scan.xml 192.168.1.0/24

# Start the server
python3 manage.py runserver 0:8000
```

## Docker

```bash
docker build -t net-scanner:task .
docker run -d -p 8000:8000 --name net-scanner net-scanner:task
```

Place Nmap XML files in the mounted `/opt/xml` volume for them to appear in the interface.

## Requirements

- Python 3
- Django
- Nmap (for active scanning)
- wkhtmltopdf (for PDF reports)
