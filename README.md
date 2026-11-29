# Parallel image-to-text processing on AWS

## The problem

A user submits a text file containing one image URL per line and receives a local HTML table pairing each image with its recognized text. The service must handle several clients at once, distribute individual images across workers, and tell each client when its own batch is ready. The client also supplies a target number of images per worker so that a long manifest can use more EC2 capacity.

The input unit seen by the user is a **batch**. The unit that can be parallelized is an **image**. If a manifest contains twelve URLs, one slow download should occupy one worker while other workers continue recognizing the remaining images. If two clients submit manifests at the same time, their workers can share capacity, but the images and replies for one client must still be associated with that client's result page. Finally, a failed image needs an entry of its own so that the user can tell which URL caused the problem.

This leads to three different kinds of state. S3 holds whole files, SQS carries work and completion messages, and the manager tracks how many results are still due for each submission. The client only needs the ability to submit a batch and retrieve its result. It does not have to locate or communicate with individual workers.

## Client, manager and worker architecture

![Sequence diagram tracing a manifest from client to manager, image tasks to EC2 workers, and the result back to the submitting client](assets/architecture.svg)

## Following one batch

**Submission.** The Java client stages the manifest in S3, starts or locates the manager and sends a job message via SQS. Passing a reference lets the manager read a large manifest without packing every URL into the control message.

**Dispatch.** The manager's message receiver directs client requests and worker replies to separate handlers. The client-task handler reads the manifest, opens a record for that client, updates worker demand and enqueues one task per URL. A job ID and source index travel with each task so two clients can process the same URL independently.

**Recognition.** An EC2 worker polls the task queue, downloads the image and calls the Asprise English OCR engine. While working it periodically extends the message's visibility timeout. A reply carries the source URL and either recognized text or an error description.

**Collection.** The manager collects URL/text pairs by index in a concurrent map. When its outstanding count reaches zero it writes a result object to S3 and sends its key to the client's reply queue. The client reads the object and builds the HTML locally. Iterating the map gives the table no guaranteed input order. A duplicate worker reply can also decrement the completion counter twice, even though the map keeps a single entry for that index.

### A twelve-image request in flight

Suppose the only active client submits twelve URLs and requests five images per worker. The manager computes a target of three workers by rounding 12/5 upward. If two are already active, it can request one more. Each worker receives one URL at a time. A worker that completes quickly can pick up another image while a slower worker still owns its first message. The target of five is a capacity-setting input. It does not permanently assign a bundle of five URLs to a particular EC2 instance.

For concurrent clients the code maintains a total outstanding-task counter and an aggregate of the active clients' tasks-per-worker settings. It divides the first by the second, rounds up and caps the desired pool at 17. That formula can behave differently from adding independent capacity requests. Two clients each submitting twelve outstanding images at a target of five contribute 24 to the numerator and ten to the denominator, yielding three desired workers. A comparison across increasing client counts therefore also exercises the scaling policy. [Worker-pool calculation](manager/src/main/java/PostmanService.java)

### Completion, retries and process lifetime

A visible task is available to another worker if its current owner stops extending its visibility timeout. The worker sends its result before deleting the original task. This order allows a completed result to reach the manager even when a worker fails around the time of acknowledgment. It also creates a window for duplicate delivery. The source index gives the result map a stable identity for repeated image tasks. The separate completion counter needs the same identity check to count a logical image exactly once.

The manager's in-memory counters matter for another reason. The manifest and a completed result file can be read back from S3, but unfinished per-client bookkeeping lives in the running manager process. A client ping can detect loss of contact. Reconstructing every in-flight job after a restart would require reconciling those counters with the original manifests and completed image records. This implementation is most readily inspected with a bounded batch and a single manager lifetime.

## What the scaling experiment measured

![Elapsed seconds for increasing numbers of simultaneous clients on AWS](assets/client-scaling.png)

The recorded run took roughly **145 seconds with one client** and **203 seconds with nine concurrent clients**. That interval includes JAR staging, instance startup, recognition and delivery. It answers how long a submitting client might wait under that setup. Image-level throughput and transcription accuracy would each require separate measurements.

The three entry points expose the protocol directly. Follow [client submission and HTML rendering](client/src/main/java/App.java), [manager dispatch](manager/src/main/java/LocalTaskHandler.java), [worker recognition](worker/src/main/java/Worker.java) and [result collection](manager/src/main/java/WorkerTaskHandler.java).

### Reading the benchmark as a client

Subtracting the endpoints gives about 58 additional seconds at nine clients, roughly 40% more elapsed time than the single-client run. The same graph cannot tell us how much of those 58 seconds was spent waiting for capacity, downloading images, recognizing text or uploading results. A warm worker pool with identical images would answer a different performance question. Likewise, a returned HTML row establishes that a task completed, while OCR quality requires comparing its characters or words with a reference transcription.

To check the end-to-end contract on a deployed instance, submit two distinct images whose text is known and inspect the URL/text pairs in the resulting table. Include a broken image URL to exercise the per-image error path. Match rows by URL, since result collection is unordered. Running two clients with overlapping input URLs additionally exercises the job ID used to direct each completion notification.

## Build and run

Use JDK 8 and Maven 3.9. From the repository root, copy the example settings, enter the deployment values, then build all three executable JARs. Keep the working directory at the repository root when launching the client. Create `urls.txt` there with one publicly reachable image URL per line.

```bash
cp deployment.properties.example deployment.properties
# Set bucket, ami and instanceProfile in deployment.properties before packaging.
mvn package
java -jar client/target/client.jar urls.txt results.html 5
```

The last argument sets the target number of images per worker and accepts integers from 1 to 15. The client uses the AWS SDK default credential chain. S3 and SQS run in us-west-2 and compute runs in us-east-1. The AMI must support the packaged OCR engine, Java and the AWS CLI. The instance profile needs access to the deployment resources.

Use an isolated AWS environment and a dedicated bucket. The services use fixed queue names and EC2 tags. Passing the optional fourth argument `-t` requests shutdown after outstanding work finishes, including removal of the deployment bucket and queues.
