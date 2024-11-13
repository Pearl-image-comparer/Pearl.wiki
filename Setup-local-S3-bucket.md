In order to test observation images locally you will need a local S3 bucket for development. The best way to do this is by using S3 compatible object storage called [MinIO](https://min.io/). This is going to take some effort to set up so buckle up!

First you'll need to start the MinIO server which can be easily done through Docker like so: `docker run -p 9000:9000 -p 9001:9001 minio/minio:latest server /data --console-address ":9001"`. This will start the S3 API on port 9000 and the admin WebUI on port 9001. Go ahead and navigate to the WebUI (http://localhost:9001/). Log in with the default credentials which are `minioadmin` for both username and password.

![image](https://github.com/user-attachments/assets/8ea9280f-53d8-46d2-98c6-31924ef85eef)

Next, you will need to create a bucket. Click the "Create a Bucket" link on the front page.

![image](https://github.com/user-attachments/assets/9ce54c7c-122e-4f2c-b910-62aeed9a2eee)

Then fill out the bucket name which can be whatever you want. I'm going to use "pearl" for this example. Then hit "Create Bucket".

![image](https://github.com/user-attachments/assets/588adadb-9ed1-4726-ba98-30508afdb54e)

After that go back to the "Object Browser" tab and open the newly created bucket.

![image](https://github.com/user-attachments/assets/250779da-c0e8-4b40-b548-237dd24ba4b2)

Now you should create a new path for the observation images. This can be configured with the `S3_IMAGE_PATH` environment variable, but it defaults to "observations" so we're going to use that. Hit "Create new path" just below the "Upload" button.

![image](https://github.com/user-attachments/assets/7c04c6b8-ac3f-4b14-8eca-ea26b394cba7)

Fill out the details.

![image](https://github.com/user-attachments/assets/188fd66d-8d76-4a7c-948f-ebddfd9e7302)

And hit "Create". Now the bucket is all set up but we still need to specify the region for our server. Navigate to the "Configuration" tab and specify whatever region you'd like.

![image](https://github.com/user-attachments/assets/2b056772-b771-44c8-9278-888ba829aa8a)

Hit "Save" and restart the server when asked. Next we'll have to create access key for our client. Navigate to "Access Keys" and "Create access key".

![image](https://github.com/user-attachments/assets/d8bde495-8e2d-4d20-a764-20b2523a1abf)

Hit "Create" and copy the access key details, you'll need them later.

![image](https://github.com/user-attachments/assets/1bac005d-ea22-49f7-8093-e9c07c88f045)

Now you should have a fully functioning local S3 bucket. Let's set the environment variables in our `.env` file to something like this:
```env
S3_REGION=my-pc-1
S3_ENDPOINT="http://localhost:9000"
S3_BUCKET=pearl
S3_ACCESS_KEY_ID=QAILFWJ8laxk9EoFF5UV
S3_ACCESS_KEY=JdD97U8PM5LeNtWLO2ZGBK1rVIpU2HINY0qVmdd2
S3_PATH_STYLE=true
```
Most of these settings should be self-explanatory, just make sure to specify the same settings as you did for your MinIO server and S3 bucket. The only thing to note here is that you'll need to specify `S3_PATH_STYLE=true` which means that the client will make S3 API requests in format `<host>/<bucket>/<key>` instead of `<bucket>.<host>/<key>`. This is required for the MinIO server which is running under `localhost` but **SHOULD NOT** be used in production when using AWS S3.