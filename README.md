# Queue-driven cloud OCR

Submit a text file of image URLs and receive an HTML page pairing the images with their recognized English text. Three Java processes split client coordination, job scheduling and recognition. Multiple clients can use the same manager.

```mermaid
flowchart LR
    C[Local client] -->|manifest| S[(S3)]
    C -->|job ID and manifest key| M[Manager via SQS]
    M -->|one task per image| Q[(Worker queue)]
    Q --> W[EC2 workers · Asprise OCR]
    W -->|text and source index| M
    M -->|ordered result| S
    M -->|completion message| C
```

The manager adjusts the worker count to demand. A worker extends the visibility timeout during recognition. The manager collects results by source index so that parallel completion order does not reorder the output page.

## Measured behavior

The recorded end-to-end experiment increased simultaneous clients from one to nine. Elapsed time rose from roughly 145 to 203 seconds. The benchmark includes JAR staging and startup. It measures service latency rather than isolated OCR throughput.

![Elapsed time versus concurrent clients in the recorded AWS run](assets/client-scaling.png)

## Build and run

Use JDK 8 and Maven 3.9. From the repository root, copy the example settings, enter the deployment values, then build all three executable JARs. Keep the working directory at the repository root when launching the client.

```bash
cp deployment.properties.example deployment.properties
# Set bucket, ami and instanceProfile in deployment.properties before packaging.
mvn package
java -jar client/target/client.jar urls.txt results.html 5
```

Place one publicly readable image URL per line. The last argument sets the target number of images per worker. The client uses the AWS SDK default credential chain. S3 and SQS run in us-west-2 and compute runs in us-east-1. The AMI must support the packaged OCR engine, Java and the AWS CLI. The instance profile needs access to the deployment resources.

Use an isolated AWS environment and a dedicated bucket. The services use fixed queue names and EC2 tags. Passing the optional fourth argument `-t` requests shutdown after outstanding work finishes, including removal of the deployment bucket and queues.
