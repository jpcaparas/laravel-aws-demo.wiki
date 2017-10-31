# About S3 

From [the product page](https://aws.amazon.com/s3/details/):

> Amazon S3 stores data as objects within resources called "buckets". You can store as many objects as you want within a bucket, and write, read, and delete objects in your bucket. Objects can be up to 5 terabytes in size.
You can control access to the bucket (who can create, delete, and retrieve objects in the bucket for example), view access logs for the bucket and its objects, and choose the AWS region where a bucket is stored to optimize for latency, minimize costs, or address regulatory requirements.

# Steps

1. Ensure that you have populated these directives on the `.env` file:
    - `AWS_S3_BUCKET_NAME`
    - `AWS_S3_REGION`

1. Run `php artisan config:cache`.

1. Send a `POST` request to the `aws/s3/upload` URI:

    ![aws-s3-upload](https://i.imgur.com/dEwsZwOl.png)

1. A successful upload should give you an `ObjectURL` that you can check for yourself:

    ![aws-s3-upload-success](https://i.imgur.com/rNDm4RNl.png)

    _(The default [content disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition) for S3 would be for files to download automatically and not display on the browser.)_

1. Confirm that the file actually now exists on your S3 file system:

    ![aws-s3-upload-success-aws-dashboard](https://i.imgur.com/h7BkR57l.png)


# Questions

> How do I allow/restrict other websites from displaying my S3-stored files (e.g. images).

You can configure [Cross-Origin Resource Sharing (CORS)](http://docs.aws.amazon.com/AmazonS3/latest/dev/cors.html#how-do-i-enable-cors) on individual buckets. This effectively prevents un-whitelisted hostnames from [hotlinking](https://simple.wikipedia.org/wiki/Hotlinking) and embedding your bucket resources. This way, only those who have been whitelisted can:

- Use your CSS stylesheets/JavaScripts
- Display your images

---

> How do I want get more granular control over my bucket?

There are numerous guides about [establishing bucket policies](http://docs.aws.amazon.com/AmazonS3/latest/dev/example-bucket-policies.html). Have a read at this official article from AWS.

Bucket policies can help you:

- Restrict access to specific IP addresses
- Restrict access to specific HTTP referrer

... and a lot more.