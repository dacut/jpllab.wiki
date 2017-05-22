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
        "City": "<name of city>", (REQUIRED)
        "Status": "SUCCESS|ERROR", (REQUIRED)
        "ErrorMessage": "<why the request failed>", (REQUIRED if error)
        "Province": "<name of province>", (REQUIRED if successful)
        "CountryCode": "<ISO country code>", (REQUIRED if successful)
        "LatitudeScan": nn.n, (REQUIRED: latitude scanned around city)
        "LongitudeScan": nn.n, (REQUIRED: longitude to scan around city)
        "Images": ["s3://landsat-pds/...", ...] (REQUIRED: URLs of the images found).
    }
