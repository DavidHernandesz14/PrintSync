
# PrintSync — Concurrent 3D Printer Management System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Testing](https://img.shields.io/badge/Testing-14_Tests_Passed-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-Locally_Implemented-success?style=flat-square)

## Project Overview

PrintSync is a full-stack 3D printer management and scheduling system designed to demonstrate practical applications of operating systems concepts, concurrent programming, backend development, and database management.

The system simulates three independent 3D printers operating concurrently and manages print jobs using a non-preemptive Shortest Job First (SJF) scheduling algorithm.

A FastAPI backend coordinates job scheduling, printer execution, and database operations, while an interactive web dashboard allows users to submit jobs, monitor printer activity, and analyze scheduling performance in real time.

PrintSync was developed as an academic final project and is maintained as a standalone software engineering portfolio project.

## Key Features

- Three concurrent simulated 3D printers
- Non-preemptive Shortest Job First scheduling
- Thread-safe priority queue
- Multithreaded printer execution
- Interactive web dashboard
- Real-time printer progress monitoring
- REST API developed with FastAPI
- SQLite database persistence
- Recovery of interrupted jobs after server restart
- Completed-job history
- Waiting-time and turnaround-time calculations
- Automated functional testing
- Interactive REST API documentation

## System Architecture

PrintSync follows a modular client-server architecture that separates the user interface, backend application logic, scheduling system, printer simulation, and database operations.

```text
              Web Dashboard
          HTML / CSS / JavaScript
                     |
                 HTTP / JSON
                     |
              FastAPI Server
                 /       \
                /         \
        SJF Scheduler   SQLite Database
               |
        Thread-Safe Queue
               |
       +-------+-------+
       |       |       |
    Printer  Printer  Printer
       1       2       3
```

### Frontend

The frontend provides an interactive browser-based interface for managing and monitoring print jobs.

Responsibilities include:

- Submitting print jobs
- Displaying pending jobs
- Starting the scheduler
- Monitoring printer availability
- Displaying printing progress
- Viewing completed jobs
- Presenting scheduling statistics

The dashboard retrieves updated information from the backend through REST API polling.

### Backend

The backend is implemented using Python and FastAPI.

Responsibilities include:

- Processing HTTP requests
- Managing print jobs
- Coordinating scheduler operations
- Managing printer availability
- Handling concurrent execution
- Performing database operations
- Returning application statistics

### Database

SQLite provides persistent storage for print jobs and their associated execution information.

Completed job records remain available after the application server is stopped and restarted.

The system also supports recovery of interrupted jobs.

## Scheduling Algorithm

PrintSync implements the non-preemptive Shortest Job First (SJF) scheduling algorithm.

Jobs are prioritized according to their estimated printing duration. When a printer becomes available, the scheduler selects the shortest remaining job from the priority queue.

Jobs with equal estimated durations retain their original submission order.

### Scheduling Process

1. The user submits a print job and its estimated duration.
2. The backend stores the job and adds it to the scheduling queue.
3. The scheduler prioritizes pending jobs by duration.
4. Available printers receive the shortest remaining jobs.
5. Printer worker threads execute jobs concurrently.
6. Completed jobs are recorded in the SQLite database.
7. Scheduling statistics are updated and displayed.

### Scheduling Characteristics

| Characteristic | Implementation |
|---|---|
| Scheduling Algorithm | Shortest Job First |
| Scheduling Type | Non-preemptive |
| Number of Printers | 3 |
| Execution Model | Concurrent worker threads |
| Queue Structure | Thread-safe priority queue |
| Equal-Duration Jobs | Submission order |
| Job Storage | SQLite |

SJF can reduce average waiting time compared with First In, First Out (FIFO) scheduling for certain workloads.

However, longer jobs may experience starvation when shorter jobs are repeatedly prioritized.

## Concurrent Programming

PrintSync uses Python threading to simulate multiple printers operating independently.

Each printer processes its assigned job while other printers continue executing their own tasks.

A thread-safe priority queue coordinates job distribution and helps prevent synchronization issues when multiple printer workers access shared scheduling resources.

This implementation demonstrates practical applications of:

- Multithreading
- Concurrent task execution
- Shared resource management
- Thread synchronization
- Priority-based scheduling
- Worker-thread architecture

## Performance Metrics

The dashboard calculates and displays scheduling performance metrics.

### Waiting Time

The time a job spends waiting before execution begins.

```text
Waiting Time = Start Time - Batch Start Time
```

### Turnaround Time

The total elapsed time from the beginning of the scheduling batch until the job is completed.

```text
Turnaround Time = Completion Time - Batch Start Time
```

### Average Waiting Time

```text
Average Waiting Time = Total Waiting Time / Number of Jobs
```

### Average Turnaround Time

```text
Average Turnaround Time = Total Turnaround Time / Number of Jobs
```

These measurements allow users to evaluate scheduler behavior and printer utilization.

## Functional Verification

The application was tested locally using a workload consisting of five print jobs with different estimated execution durations.

### Test Workload

| Print Job | Duration |
|---|---:|
| Phone Stand | 30 seconds |
| Gear Assembly | 15 seconds |
| Keychain | 5 seconds |
| Sensor Housing | 20 seconds |
| Mounting Bracket | 10 seconds |

### Observed Execution Results

| Print Job | Assigned Printer | Duration | Waiting Time | Turnaround Time |
|---|---|---:|---:|---:|
| Keychain | Printer 1 | 5.00 s | 0.00 s | 5.05 s |
| Mounting Bracket | Printer 2 | 10.00 s | 0.02 s | 10.10 s |
| Gear Assembly | Printer 3 | 15.00 s | 0.02 s | 15.08 s |
| Sensor Housing | Printer 1 | 20.00 s | 5.08 s | 25.11 s |
| Phone Stand | Printer 2 | 30.00 s | 10.13 s | 40.18 s |

The three shortest jobs were assigned to available printers first. The remaining jobs were assigned as printers became available.

These results demonstrate successful priority-based scheduling and concurrent printer execution.

### Manual Testing Results

| Test | Result |
|---|---|
| FastAPI server startup | Passed |
| Web dashboard accessibility | Passed |
| REST API documentation | Passed |
| Print job submission | Passed |
| Shortest Job First scheduling | Passed |
| Concurrent printer execution | Passed |
| Completed job tracking | Passed |
| Scheduling statistics | Passed |
| SQLite persistence after server restart | Passed |

Database persistence was verified by restarting the application server and confirming that all seven existing completed-job records remained available.

## Automated Testing

PrintSync includes 14 automated tests covering scheduling, REST API functionality, and database persistence.

| Test Category | Tests Passed |
|---|---:|
| Scheduling | 5/5 |
| REST API | 6/6 |
| Database Persistence | 3/3 |
| **Total** | **14/14** |

Run the automated test suite using:

```bash
python -m pytest -v
```

## Technologies Used

### Backend Development

- Python
- FastAPI
- Uvicorn
- Pydantic
- Python Threading
- PriorityQueue

### Frontend Development

- HTML
- CSS
- JavaScript
- REST API integration
- Dynamic dashboard updates

### Database

- SQLite
- Persistent data storage
- Database queries
- Job recovery

### Testing and Development Tools

- pytest
- HTTPX
- Git
- GitHub

## Repository Structure

```text
PrintSync/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── printer.py
│   └── scheduler.py
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── tests/
│   ├── test_api.py
│   ├── test_persistence.py
│   └── test_scheduler.py
│
├── .gitignore
├── requirements.txt
└── README.md
```

### Backend Components

| File | Responsibility |
|---|---|
| `main.py` | FastAPI application and REST API endpoints |
| `database.py` | SQLite database management and persistence |
| `printer.py` | Individual printer simulation and job execution |
| `scheduler.py` | SJF scheduling, job queue management, and concurrency |

### Frontend Components

| File | Responsibility |
|---|---|
| `index.html` | Dashboard structure and user interface |
| `style.css` | Dashboard styling and visual presentation |
| `script.js` | API communication and dynamic dashboard updates |

## Getting Started

### Requirements

- Python 3
- pip
- Git (optional if downloading the repository as a ZIP)
- Modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/DavidHernandesz14/PrintSync.git
cd PrintSync
```

Alternatively, download the repository as a ZIP file and extract it.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Start the Application Server

From the root directory of the project, run:

```bash
python -m uvicorn backend.main:app --reload
```

The FastAPI application will start a local development server.

### 5. Access the Dashboard

Open the following address in a web browser:

[PrintSync Local Dashboard](http://127.0.0.1:8000/)

### 6. Access the REST API Documentation

FastAPI provides automatically generated interactive API documentation through Swagger UI.

[PrintSync REST API Documentation](http://127.0.0.1:8000/docs)

The API documentation allows developers to explore and test backend requests directly from their browser.

### 7. Stop the Server

Press:

```text
Ctrl + C
```

Completed print-job records are retained in the local SQLite database.

## Application Hosting

PrintSync is currently implemented as a locally hosted full-stack application.

The FastAPI server serves both the frontend dashboard and backend API functionality. No separate frontend development server is required.

The local server must be running to access the dashboard or interact with the REST API.

This repository contains the source code, dependencies, and setup instructions necessary to run the application locally.

**Public cloud deployment is not currently implemented.**

## Engineering Skills Demonstrated

- Full-stack software development
- Client-server architecture
- Operating systems concepts
- Non-preemptive scheduling algorithms
- Multithreading and concurrency
- Thread synchronization
- Priority queue implementation
- REST API development
- Database design and persistence
- Frontend and backend integration
- Performance measurement
- Automated software testing
- Functional system verification
- Technical documentation

## Current Limitations

- Printers are simulated rather than connected to physical 3D printing hardware.
- Jobs are currently submitted and scheduled in batches.
- Non-preemptive scheduling does not interrupt running jobs.
- Longer jobs may experience starvation under certain workloads.
- The dashboard uses API polling instead of WebSocket communication.
- The application is designed primarily for local, single-user operation.
- Public cloud hosting and multi-user authentication are not implemented.

## Future Improvements

- Integration with physical 3D printers
- Additional scheduling algorithms, including FIFO and Round Robin
- Scheduling algorithm performance comparisons
- Dynamic job submission during active scheduling
- Job priority configuration
- WebSocket-based real-time communication
- User authentication and multi-user support
- Printer failure simulation and automatic job reassignment
- Advanced scheduling performance visualization
- Optional cloud deployment

## Author

**David Hernandez**

Computer Engineering Student

California State Polytechnic University, Pomona

[GitHub Profile](https://github.com/DavidHernandesz14) | [LinkedIn](https://www.linkedin.com/in/david-hernandez-238b4025a/)

---

*Demonstrating practical operating systems concepts through concurrent programming, intelligent job scheduling, and full-stack software engineering.*
