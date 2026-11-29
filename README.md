# Parallel image-to-text processing on AWS

A user submits a text file containing one image URL per line and receives a local HTML table pairing each image with its recognized text. The service must handle several clients at once, distribute individual images across workers, and tell each client when its own batch is ready. The client also supplies a target number of images per worker so that a long manifest can use more EC2 capacity.

![Sequence diagram tracing a manifest from client to manager, image tasks to EC2 workers, and the result back to the submitting client](assets/architecture.svg)

## Following one batch

**Submission.** The Java client stages the manifest in S3, starts or locates the manager and sends a job message via SQS. Passing a reference lets the manager read a large manifest without packing every URL into the control message.

**Dispatch.** The manager's message receiver directs client requests and worker replies to separate handlers. The client-task handler reads the manifest, opens a record for that client, updates worker demand and enqueues one task per URL. A job ID and source index travel with each task so two clients can process the same URL independently.

**Recognition.** An EC2 worker polls the task queue, downloads the image and calls the Asprise English OCR engine. While working it periodically extends the message's visibility timeout. A reply carries the source URL and either recognized text or an error description.

**Collection.** The manager collects URL/text pairs by index in a concurrent map. When its outstanding count reaches zero it writes a result object to S3 and sends its key to the client's reply queue. The client reads the object and builds the HTML locally. Iterating the map gives the table no guaranteed input order. A duplicate worker reply can also decrement the completion counter twice, even though the map keeps a single entry for that index.

## What the scaling experiment measured

![Elapsed seconds for increasing numbers of simultaneous clients on AWS](assets/client-scaling.png)

The recorded run took roughly **145 seconds with one client** and **203 seconds with nine concurrent clients**. That interval includes JAR staging, instance startup, recognition and delivery. It answers how long a submitting client might wait under that setup. Image-level throughput and transcription accuracy would each require separate measurements.

The three entry points expose the protocol directly. Follow [client submission and HTML rendering](client/src/main/java/App.java), [manager dispatch](manager/src/main/java/LocalTaskHandler.java), [worker recognition](worker/src/main/java/Worker.java) and [result collection](manager/src/main/java/WorkerTaskHandler.java).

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
