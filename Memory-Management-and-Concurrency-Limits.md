Running YOLO models is not cheap in memory. If we don’t manage concurrent jobs carefully, the app will crash under load. So, how do we know how many jobs we can run at once?

We ran analysis on the model a couple of times and came to the following numbers:

*   **Example of total available on server**: 1.75 GB (1750 MB)
    
*   **FastAPI base memory usage (idle)**: ~450 MB
    
*   **Each YOLO inference job**: ~74 MB
    

In perfect conditions, this would mean that we could run up to 18 jobs at once before maxing out memory. However, to avoid instability, it's safe to use only **60–70% of total RAM** for job processing.
    
That gives us a safe max of **8–10 concurrent jobs**, depending on other running processes, OS needs, and log activity.

<br />

* * *

<br />

# ⛑️ Extra Sefety Meajures
    
To ensure we wouldn't run int to issues, we added a memory monitor and  throttling mechanism into the worker, so it can:

* Pause job processing when memory is low.
    
* Resume when memory frees up.
    
* Retry failed jobs with exponential backoff.
    
This allows for graceful degradation under pressure, rather than total failure.
