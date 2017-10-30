# Steps

1. Ensure that you have populated these directive/s on the `.env` file:
    - `AWS_REKOGNITION_REGION`

1. Run `php artisan config:cache`.

1. Send a `POST` request to the `aws/rekognition/upload` URI:

![rekognition-request](https://i.imgur.com/3xGqkpgl.png)

# Questions