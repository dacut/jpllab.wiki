# Lab goals
We want to create the backend for processing service that:

* Receives queries for a city from an SQS queue.
* Identifies the latest images for that city.
    * Optional: Download and stitch together these images.
* Writes the results to an S3 bucket.

The inputs will be in JSON format:

    {
        "City": "<name of city>", (REQUIRED)
        "Province": "<name of province>", (OPTIONAL)
        "CountryCode": "<ISO country code>", (OPTIONAL)
        "LatitudeScan": nn.n, (OPTIONAL: latitude to scan around city, defaults to 10.0)
        "LongitudeScan": nn.n, (OPTIONAL: longitude to scan around city, defaults to 10.0)
        "ResultObject": "s3://<bucket>/<object>" (REQUIRED: where to write the results to)
    }

The outputs will be in JSON format:

    {
        "Status": "SUCCESS|ERROR", (REQUIRED)
        "ErrorMessage": "<why the request failed>", (REQUIRED if error)
        "City": "<name of city>", (REQUIRED if successful)
        "Province": "<name of province>", (REQUIRED if successful)
        "CountryCode": "<ISO country code>", (REQUIRED if successful)
        "LatitudeScan": nn.n, (REQUIRED if successful: latitude scanned around city)
        "LongitudeScan": nn.n, (REQUIRED if successful: longitude to scan around city)
        "Images": ["s3://landsat-pds/...", ...] (REQUIRED if successful: URLs of the images found).
    }

# Resources
We'll be working with the [Landsat public dataset](https://aws.amazon.com/public-datasets/landsat/).

This includes a scene description, which has been imported into S3 as `s3://jpllab.net/landsat-scenes/scene-list.gz`. This is available in Athena as the `scene_list` table.

An open source city to latitude/longitude mapping, the [Free World Cities Database](https://www.maxmind.com/en/free-world-cities-database), is available as the `world_cities` table.

If you wish to manipulate and render images, we recommend installing the [Pillow](https://python-pillow.org/) library into your virtual environment. `pip install pillow` should suffice.

You will need to create your own SQS queue. We recommend doing this through the console, but you can do it programmatically if you prefer.

# Deliverables
The primary deliverable will be an application that runs in a loop, constantly polling your SQS queue for messages. When a message is retrieved, your application should:

* Start processing the request.
* If the processing requires more time than the message visibility timeout, periodically reset the message visibility timeout.
* Write the results to the `ResultObject` location.
* Delete the SQS message.

In addition, you should write a small tool to submit requests so you can test your application.