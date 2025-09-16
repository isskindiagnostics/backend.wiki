When a user uploads an image, their request doesn’t go directly to the model. Instead, it enters a Node.js backend that validates and stores the job in Firebase while pushing it into a BullMQ queue.

A background worker process watches the queue. When it picks up a job, it sends the image to a separate FastAPI server running in Python. That server loads the trained models, performs inference, and returns the prediction. The worker then updates the corresponding job record in Firebase, storing the final result.

This queue-based architecture ensures:
* **Stability**: Only a safe number of jobs are processed in parallel.
    
* **Scalability**: The system can queue 10 or 10,000 jobs, they’ll get processed in order.
    
* **Portability**: It runs well even on small machines.
    
* **Isolation of responsibilities**: Python handles inference, Node handles requests and queueing.
    
<br />

* * *

<br />


# ⚙️ Why This Architecture?

In traditional setups, a Python backend would do everything: accept requests, run the models, and return results. But that leads to a monolithic system that becomes unstable when traffic grows.

Our architecture is divided into four main blocks, and each block does one job and does it well.

## FastAPI (Python)
This is the minimal inference server. It loads and runs the two YOLO models and exposes one or two lightweight endpoints for prediction. It doesn’t handle user traffic directly or maintain any application state.

By keeping FastAPI focused purely on model execution, we prevent it from being overloaded.


## Next.js API Routes (Node.js + TypeScript)

Here, the API acts as the front door to the backend. It receives image uploads, creates a job entry, and pushes the task to the queue. It also exposes endpoints for the frontend to check the status of a job or retrieve results later.

This decouples the user experience from the inference load. The user doesn’t have to wait for the model to finish, they just submit a job and get notified when it's ready.


## BullMQ + Redis

BullMQ gives us a powerful, reliable job queue, and Redis gives it the speed it needs. By tuning concurrency limits, retry policies, and timeouts, we can make sure our system stays within safe operating limits at all times. If 20 people upload at once, the system will process the jobs one-by-one (or in small parallel batches), protecting memory and CPU.


## Worker (Node.js)

This is a long-running process that monitors the queue, fetches jobs, sends them to FastAPI, waits for the response, and saves it on Firebase (our chosen database). It can include memory usage checks and retry logic, ensuring that failed jobs are automatically reprocessed.