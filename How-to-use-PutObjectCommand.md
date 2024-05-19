``` javascript
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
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

// Set the parameters
const params = {
    Bucket: process.env.BUCKET_NAME,
    Key: uuid,
    Body: fileBuffer,
    ContentType: file.mimetype,
};

const command = new PutObjectCommand(params);

await s3Client.send(command);
```