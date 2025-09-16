To make everything work smoothly, reliably, and within tight resource limits, we’ve combined a small set of technologies. Below, we’ll walk through all that were used in the project and explain what role it plays in the overall architecture.

<br />

***

<br />
  

# 🐍 FastAPI (Python)

FastAPI is a library that helps you create web APIs with Python. An API (Application Programming Interface) is an interface that allows other programs to communicate with your program.
  

## How does it work?

You create functions (called ‘endpoints’ or routes) that respond to HTTP requests (such as GET, POST, PUT). For example, when someone sends an image to `POST /predict`, FastAPI executes your function that processes that image and returns the result.
  

## What makes FastAPI special?

FastAPI uses Python data typing to generate automatic documentation (Swagger UI) and validation. It is also fast, almost as fast as frameworks written in lower-level languages, because it uses ASGI (async server gateway interface), which allows it to handle multiple requests at the same time. In addition, FastAPI has built-in support for asynchronous operations, ideal for applications that perform IO (input/output) such as reading files, accessing databases, or making external calls.

<br />

***

<br />

# 🤖 YOLO 

YOLO (You Only Look Once) is a family of algorithms for detecting objects in images in real time.

## How does it work?

YOLO is a predefined model, a convolutional neural network that you can train with a set of images that you mark (annotate the objects you want to detect) so that it learns to recognise patterns, shapes and colours to detect these objects.

<br />

***

<br />
  

# 📬 Next.js API Routes (Node.js + TypeScript)

Next.js is a popular framework built on top of React and Node.js. While it's often used for frontend development, it also supports writing backend logic using something called API Routes, which are essentially small serverless functions that live inside your project.


## What are API Routes?

API Routes are special files inside a Next.js project (under the `/api` folder) that act like tiny backend servers. Each file corresponds to an HTTP endpoint and can handle requests like `GET`, `POST`, etc.

You can think of them as "mini backends" that run on Node.js and respond to frontend requests, perfect for things like uploading files, validating data, or starting background jobs.

## How does it fit into this project?

In our system, the API Routes serve as the main entry point for user interactions:

1. When a user uploads an image, it’s sent to an API route (e.g. `POST /api/analyze`).
2. This route handles the request; it validates the input, stores job info in Firebase, and pushes the task into a Redis-powered queue (via BullMQ).
3. It then returns a response to the user immediately, even though the model hasn’t finished running yet.
    
This keeps the experience fast for the user while offloading the heavy work to background processes.

<br />

***

<br />

# 🔁 BullMQ

This is a powerful queue library for Node.js that helps manage background jobs reliably and efficiently.

In a system where users are uploading images to be processed by heavy machine learning models, you can’t afford to process everything at once, especially if you're on a small server with limited RAM. That’s where a queue system becomes essential.


## Why do we need a queue?

Imagine 100 users send images at the same time. If your backend tried to process all those requests immediately, it would crash; there isn’t enough CPU or memory to handle that kind of load in parallel.

With BullMQ:

- Each request is added to a queue, instead of being processed right away.
- A separate process (called a worker) listens to this queue and handles one or or a few jobs at a time.
- If a job fails (e.g. due to memory limits), it can automatically retry later.
- Define limits for concurrent jobs, delays, backoff strategies, and job expiration.

## What is a worker?

In queue systems like BullMQ, a worker is the process that actually does the work. It’s responsible for:

- Fetching jobs from the queue (stored in Redis)
- Running the logic (e.g., sending an image to FastAPI for prediction)
- Saving the result to Firebase
- Marking the job as complete or failed
    
In our architecture, the worker runs independently of the API. This separation keeps your request-handling logic fast and your inference logic controlled and safe.
    

## How BullMQ works in this project

In our project, BullMQ gives you full control over the lifecycle of a job,  from queuing to retries to cleanup: 

1.  The API Route receives an image and pushes a job to the queue (e.g., `"image-analysis"`).
    
2.  The job is stored in Redis (BullMQ’s backend).
    
3.  A worker continuously monitors this queue.
    
4.  When memory is available, the worker picks up a job and sends the image to FastAPI.
    
5.  Once the model returns predictions, the job is marked as **complete** and saved in Firebase.


## Key Takeaways

In this architecture, the API Route **does not return the prediction directly**. Instead, it returns an acknowledgment that the job was received and queued (with a `jobId`). The frontend can retrieves the result from Firebase using this `jobId`, and also check the current status of the job/analysis.

This pattern where the API **just queues the work**, and the **result is retrieved later**, is called asynchronous processing. It’s great because:

- You avoid timeouts or crashes caused by long-running model inference.
- The frontend stays fast and responsive.
- You can support thousands of users without overloading the backend.
    
<br />

***

<br />


# 🧠 Redis

Redis is an in-memory database, which means it stores all its data directly in RAM, rather than on a traditional disk. That makes it incredibly fast for both reads and writes, which is exactly what you would want for a queue system.

## Why is Redis used here?

Queues need to be fast and responsive. When a user submits an image, we want that job to go into the queue immediately. Likewise, when the worker is ready to process a job, it shouldn’t have to wait around.
    
BullMQ uses Redis to store and manage all its jobs. Each job becomes a data entry in Redis, and Redis keeps track of:

- When it was added
- Its current status
- How many times it failed or retried
- Its result or error (if applicable)
    

## What happens behind the scenes?

On background, this is what is happening:

1.  When a job is added to BullMQ, it's stored in Redis.
    
2.  BullMQ monitors the queue stored in Redis and ensures jobs are dispatched properly to workers
    
3.  Once processed, the job is marked as complete (or failed), and optionally removed from the queue.
    
4.  Redis can persist job data for debugging or analytics, or clean them up automatically (e.g. keep only the last 1000 jobs).
    

## Job Cleanup & Keeping Redis Healthy

By default, Redis stores everything in memory, and BullMQ keeps all job history unless you tell it otherwise. To avoid memory overload over time, we configure BullMQ to automatically clean up old jobs.

We do that because:
- Every job (completed or failed) takes up space in Redis memory.
- Without cleanup, jobs can accumulate indefinitely.
- Our server currently has limited RAM (1.75 GB), so we must stay lean.

    
To have this functioning, in our queue we define `age` and `count` for completed and failed jobs.


| Config. | Acts As...         |
| ------- | ------------------ |
| `age`   | Time-based limit   |
| `count` | Volume-based limit |


Using both means that we avoid memory leaks in both slow and high-traffic systems, and ensure old jobs don't pile up and fast traffic doesn't overload memory.

<br />

***

<br />

# 🔥 Firebase

Firebase is a cloud platform by Google that offers various tools for building apps. In our case, we use:

- **Firestore**: a NoSQL cloud database to store job metadata (like status, result, errors, timestamps).
 -  **Storage**: a service to store and serve user-uploaded images.


## What kind of data do we save?

For each job, we create a document like this in Firestore:

```json
{
  "status": "processing",     // or "done", "error"
  "createdAt": "...",
  "completedAt": "...",
  "imageUrl": "...",
  "result": {...},            // model prediction (when ready)
  "error": "...",             // error message (if any)
  "failedAt":"..."            // failed time (if any)
}
```

And the image gets saved under a path like:

```bash
users/{userId}/jobs/{jobId}/image.jpg
```

This structure makes it easy to track jobs per user, reuse the image on the frontend if needed, and serve predictions to the UI when ready.

<br />

***

<br />

# 🐳 Docker & Docker Compose

In a system with multiple moving parts, keeping everything working together on different machines or cloud servers can be a mess. That’s where **Docker** and **Docker Compose** come in.


## What is Docker?

Docker is a tool that lets you package your application and all its dependencies into a lightweight, isolated unit called a container. A container includes:

- Your code
- The programming language (e.g. Python, Node.js)
- Libraries and system dependencies

Docker is nice to use because containers run the same anywhere: your laptop, a staging server, or production in the cloud. No more “works on my machine” problems.


## What is Docker Compose?

Docker Compose is a tool that lets you run multiple containers together with one command. You define all your services in a file called `docker-compose.yml`, and Docker Compose takes care of:

- Starting each service
- Connecting them via a private network
- Managing environment variables, volumes, and ports
    
Docker Compose is nice to use because modern apps are made of multiple services that need to work together. Compose lets you run them all as one unit.


## Why are we using Docker in this project?

Our system has 3 main services, and each of them needs its own runtime and config. For that reason, docker helps us:

- Isolate these services (no interference between Python/Node/Redis)
- Deploy easily: spin up the exact same environment in the cloud (like Azure)
- Work locally without installing everything manually
- Restart everything with one command: `docker-compose up`


## What does Docker Compose actually do here?

It starts all your services and connects them:

```yaml
services:
  python-backend:
    image: our-fastapi-image
    ...
  node-worker:
    image: our-node-worker
    ...
  redis:
    image: redis
    ...
```

Docker Compose automatically creates a private network so containers can talk to each other by name (e.g. `http://python-backend:8000`), maps ports so you can access your API locally, shares environment variables, and mounts the code for live reload during development.