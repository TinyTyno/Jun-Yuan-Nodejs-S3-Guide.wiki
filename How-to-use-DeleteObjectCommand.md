``` javascript
import { S3Client, DeleteObjectCommand } from '@aws-sdk/client-s3';
```
``` javascript
// Create an S3 client service object
const s3Client = new S3Client({
    region: process.env.BUCKET_REGION,
    credentials: {
        accessKeyId: process.env.ACCESS_KEY_ID,
        secretAccessKey: process.env.SECRET_ACCESS_KEY
    }
});

//Set the parameters
const params = {
    Bucket: process.env.BUCKET_NAME,
    Key: imageUUID
};

//Command to delete the object
const command = new DeleteObjectCommand(params);

await s3Client.send(command);
```
