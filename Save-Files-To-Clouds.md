# Save Files To Clouds
You can save your files to a cloud by passing an array of cloud configuration to the `save` method. 

## To a Cloud
``` php
$api = 'https://www.aminyazdanpanah.com/api/v1.0/video/uploading';
$method = 'POST';
$current_percentage = 0;
$options = [
    'auth' => ['username', 'password', 'digest'],
    'progress' => function(
        $downloadTotal,
        $downloadedBytes,
        $uploadTotal,
        $uploadedBytes
    ) use (&$current_percentage) {
        $percentage = ($uploadTotal > 500) ? intval(($uploadedBytes / $uploadTotal) * 100) : 0;
        if ($current_percentage !== $percentage) {
            // You can update a field in your database or log it into a file
            // You can also create a socket connection and show the progress to users
            echo sprintf("\r Uploading... (%s%%)[%s%s]", $percentage, str_repeat('#', $percentage), str_repeat('-', (100 - $percentage)));
            $current_percentage = $percentage;
        }
    },
];

$cloud = new \Streaming\Clouds\Cloud($api, $method, $options);
$cloud_upload_options = [
    'name' => MY_FILES_name
    'headers' => [
        'User-Agent'        => 'Mozilla/5.0 (compatible; AminYazdanpanahBot/1.0; +http://aminyazdanpanah.com/bots)',
        'Accept'            => 'application/json',
        'Authorization'     => 'Bearer ACCESS_TOKEN'
    ]
];

$to_cloud = [
    'cloud' => $cloud,
    'options' => $cloud_upload_options
];

$dash->save(null, $to_cloud);
```
A path can also be passed to save a copy of files on your local machine:
``` php
$hls->save('/var/www/media/videos/hls/test.m3u8', $to_cloud);
```

## TO Amazon S3
You can save and upload entire packaged video files to **[Amazon S3](https://aws.amazon.com/)**. For uploading files, you need to have credentials.
``` php
$config = [
    'version'     => 'latest',
    'region'      => 'us-west-1',
    'credentials' => [
        'key'    => 'my-access-key-id',
        'secret' => 'my-secret-access-key',
    ]
];

$aws_cloud = new \Streaming\Clouds\AWS($config);
$aws_cloud_upload_options = [
    'dest' => 's3://bucket'
];

$to_aws_cloud = [
    'cloud' => $aws_cloud,
    'options' => $aws_cloud_upload_options
];

$dash->save(null, $to_aws_cloud);
```
A path can also be passed to save a copy of files on your local machine.
``` php
$hls->save('/var/www/media/videos/hls/test.m3u8', $to_aws_cloud);
```

## TO Google Cloud Storage
You can save and upload entire packaged video files to **[Google Cloud Storage](https://console.cloud.google.com/storage)**. For uploading files, you need to have credentials.
``` php
$config = [
    'keyFilePath' => __DIR__ . "/amin-723b115176e9.json"
];
$bucket = 'staging.amin-158006.appspot.com';

$google_cloud = new \Streaming\Clouds\GoogleCloudStorage($config, $bucket);
// You can add options to the upload/download method(e.g. encryption) or it can be null
$google_cloud_upload_options = [
    'encryptionKey' => base64EncryptionKey,
    OTHER_OPTION => OTHER_VALUE_OPTIONS
];

$to_google_cloud= [
    'cloud' => $google_cloud,
    'options' => $google_cloud_upload_options
];

$dash->save(null, $to_google_cloud);
```
A path can also be passed to save a copy of files on your local machine.
``` php
$hls->save('/var/www/media/videos/hls/test.m3u8', $to_google_cloud);
```

## TO Microsoft Azure Storage
You can save and upload the entire files to **[Microsoft Azure Storage](https://azure.microsoft.com/en-us/features/storage-explorer/)**. For uploading files, you need to have credentials.
``` php
$connectionString = 'DefaultEndpointsProtocol=https;AccountName=<yourAccount>;AccountKey=<yourKey>';

$microsoft_azure = new \Streaming\Clouds\MicrosoftAzure($connectionString);
$microsoft_azure_upload_options = [
    'container' => 'your_container'
];

$to_microsoft_azure = [
    'cloud' => $microsoft_azure,
    'options' => $microsoft_azure_upload_options
];

$dash->save(null, $to_microsoft_azure);
```

## TO a Custom Cloud
You can upload your file to a custom cloud.
You can create a custom cloud by implementing `CloudInterface`:
``` php
use Streaming\Clouds\CloudInterface;

class CustomCloud implements CloudInterface
{

    /**
     * Upload a entire directory to a cloud
     * @param string $dir
     * @param array $options
     */
    public function uploadDirectory(string $dir, array $options): void
    {
        // TODO: Implement uploadDirectory() method.
    }

    /**
     * Download a file from a cloud
     * @param string $save_to
     * @param array $options
     */
    public function download(string $save_to, array $options): void
    {
        // TODO: Implement download() method.
    }
}
```

After creating your own cloud class, you can easily pass the cloud options to the `openFromCloud` method:
``` php
$custom_cloud = new CustomCloud();
// The array below will be passed to the `uploadDirectory` method in the `CustomCloud` class.
$custom_cloud_upload_options = [
    YOUR_OPTIONS => YOUR_VALUE_OPTIONS
];

$to_custom_cloud = [
    'cloud' => $custom_cloud,
    'options' => $custom_cloud_upload_options
];

$video = $ffmpeg->openFromCloud($to_custom_cloud);
``` 


## TO multiple Clouds
You can save your files to multiple clouds:
``` php
$dash->save(null, [$to_aws_cloud, $to_google_cloud, $to_microsoft_azure, $to_custom_cloud]);
``` 
A path can also be passed to save a copy of files on your local machine.
``` php
$hls->save('/var/www/media/videos/hls/test.m3u8', [$to_google_cloud, $to_custom_cloud]);
```
