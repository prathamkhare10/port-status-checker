# Port Status Checker

A Python-based TCP port scanning utility developed as part of the Workora Cybersecurity Internship – Task 2.

The tool checks TCP ports on a target host, identifies their connection status, retrieves service banners and generates a scan log.

## Features

- Accepts IP addresses and hostnames.
- Supports individual ports, comma-separated lists and port ranges.
- Identifies open, closed, filtered and error states.
- Uses concurrent scanning with configurable worker threads.
- Retrieves service banners from open ports.
- Cleans banner output for safe terminal display.
- Identifies common services associated with well-known ports.
- Generates readable scan logs with timestamps and scan summaries.

## Technologies Used

- Python 3
- Socket Programming
- TCP/IP Networking
- ThreadPoolExecutor
- Concurrent Programming

## How to Run

1. Install Python 3.10 or newer.
2. Navigate to the `starter` directory.
3. Start the local practice services:

   ```bash
   python practice_server.py
   ```

4. Open a second terminal and scan the practice ports:

   ```bash
   python portcheck.py 127.0.0.1 --ports 6100-6110 --banner --log task2-scan.txt
   ```

5. Run automated tests:

   ```bash
   python check.py
   ```

## Sample Results

The scanner was tested against the supplied local practice services.

- Total ports scanned: 11
- Open ports: 5
- Closed ports: 6
- Filtered ports: 0
- Errors: 0
- Scan duration: approximately 2 seconds.

## Screenshots

### Automated Tests

![Automated test results](screenshots/tests.png)

### Port Scan Results

![Port scanning output](screenshots/scan-results.png)

### Scan Log

![Generated scan log](screenshots/scan-log.png)

### Project Structure

![Project structure](screenshots/project-structure.png)

## Testing

Successfully passed all 16 automated checks provided with the task.

Practical testing was performed using the supplied local practice services on `127.0.0.1`, covering open ports, closed ports, banner retrieval and scan log generation.

## Learning Outcomes

Through this project, I gained practical experience with Python socket programming, TCP connections, port scanning, concurrent execution and service banner identification. I also developed a better understanding of how network services respond to connection attempts and how exposed ports can be identified during basic network security assessments.

## Responsible Use

This tool is intended for educational purposes and authorized security testing only. Scan only your own computer or systems for which you have explicit permission.