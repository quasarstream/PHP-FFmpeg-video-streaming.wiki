# Open a File From Clouds
You can open a file from a cloud by passing an array of cloud configuration to the `openFromCloud` method.

## Form a Cloud
``` php
$cloud = new \Streaming\Clouds\Cloud('https://www.aminyazdanpanah.com/my_sweetie.mp4');
$from_cloud = ['cloud' => $cloud];

$video = $ffmpeg->openFromCloud($from_cloud);
```

A path to save the file, the method of request, and **[request options](http://docs.guzzlephp.org/en/stable/request-options.html)** can also be passed to the class.
``` php
$api = 'https://www.aminyazdanpanah.com/api/v1.0';
$save_to = '/var/www/media/videos/my_sweetie.mp4';
$method = 'POST';
$current_percentage = 0;
$options = [
    'auth' => ['username', 'password', 'digest'],
    'form_params' => [
        'user'      => 'USER_ID',
        'method'    => 'download',
        'file'      => ['dir3', 'videos', 'my_sweetie.mp4']
    ],
    'headers' => [
        'User-Agent'        => 'Mozilla/5.0 (compatible; AminYazdanpanahBot/1.0; +http://aminyazdanpanah.com/bots)',
        'Accept'            => 'application/json',
        'Authorization'     => 'Bearer ACCESS_TOKEN'
    ],
    'progress' => function(
        $downloadTotal,
        $downloadedBytes,
        $uploadTotal,
        $uploadedBytes
    ) use (&$current_percentage) {
        $percentage = ($downloadTotal > 500) ? intval(($downloadedBytes / $downloadTotal) * 100) : 0;
        if ($current_percentage !== $percentage) {
            // You can update a field in your database or log it into a file
            // You can also create a socket connection and show the progress to users
            echo sprintf("\r Downloading... (%s%%)[%s%s]", $percentage, str_repeat('#', $percentage), str_repeat('-', (100 - $percentage)));
            $current_percentage = $percentage;
        }
    },
];

$cloud = new \Streaming\Clouds\Cloud($api, $method, $options);
$from_cloud = ['cloud' => $cloud];

$video = $ffmpeg->openFromCloud($from_cloud, $save_to);
```
**NOTE:** This package uses **[Guzzle](https://github.com/guzzle/guzzle)** to send and receive files. [Learn more](http://docs.guzzlephp.org/en/stable/index.html).

## From Amazon S3
Amazon S3 or Amazon Simple Storage Service is a service offered by **[Amazon Web Services (AWS)](https://aws.amazon.com/)** that provides object storage through a web service interface. [Learn more](https://en.wikipedia.org/wiki/Amazon_S3)
- For getting credentials, you need to have an AWS account or you can **[create one](https://portal.aws.amazon.com/billing/signup#/start)**.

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
$aws_cloud_download_options = [
    'Bucket' => 'my-bucket-name',
    'Key' => '/videos/my_sweetie.mp4'
];

$from_aws_cloud = [
    'cloud' => $aws_cloud,
    'options' => $aws_cloud_download_options
];

$video = $ffmpeg->openFromCloud($from_aws_cloud);
```
A path can also be passed to save the file on your local machine.

## From Google Cloud Storage
**[Google Cloud Storage](https://console.cloud.google.com/storage)** is a RESTful online file storage web service for storing and accessing data on Google Cloud Platform infrastructure. The service combines the performance and scalability of Google's cloud with advanced security and sharing capabilities. It is an Infrastructure as a Service (IaaS), comparable to Amazon S3 online storage service. Contrary to Google Drive and according to different service specifications, Google Cloud Storage appears to be more suitable for enterprises. [Learn more](https://en.wikipedia.org/wiki/Google_Storage)
- For creating credentials, read the Cloud Storage Authentication found **[here](https://cloud.google.com/storage/docs/authentication)** or you can **[create it](https://console.cloud.google.com/apis/credentials)** directly (Select the "Service account key" option).

``` php
$config = [
    'keyFilePath' => '/path/to/credentials.json' // Alternativaely, you can authenticate by setting the environment variable. See https://cloud.google.com/docs/authentication/production#auth-cloud-implicit-php
];
$bucket = 'yourbucket';

$google_cloud = new \Streaming\Clouds\GoogleCloudStorage($config, $bucket);
$google_cloud_download_options = [
    'filename' => 'my_sweetie.mp4',
    OTHER_OPTION => OTHER_VALUE_OPTION
];

$from_google_cloud = [
    'cloud' => $google_cloud,
    'options' => $google_cloud_download_options
];

$video = $ffmpeg->openFromCloud($from_google_cloud);
```
A path can also be passed to save the file on your local machine.


## From Microsoft Azure Storage
**[Azure Storage](https://azure.microsoft.com/en-us/features/storage-explorer/)** is Microsoft's cloud storage solution for modern data storage scenarios. Azure Storage offers a massively scalable object store for data objects, a file system service for the cloud, a messaging store for reliable messaging, and a NoSQL store. [Learn more](https://docs.microsoft.com/en-us/azure/storage/common/storage-introduction)
- To authenticate the service, please see **[here](https://docs.microsoft.com/en-us/azure/app-service/overview-authentication-authorization)**.

``` php
$connectionString = 'DefaultEndpointsProtocol=https;AccountName=<yourAccount>;AccountKey=<yourKey>';

$microsoft_azure = new \Streaming\Clouds\MicrosoftAzure($connectionString);
$microsoft_azure_download_options = [
    'container' => 'your_container',
    'blob' => 'my_sweetie.mp4'
];

$from_microsoft_azure = [
    'cloud' => $microsoft_azure,
    'options' => $microsoft_azure_download_options
];

$video = $ffmpeg->openFromCloud($from_microsoft_azure);
```
A path can also be passed to save the file on your local machine.

## From a Custom Cloud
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
// The array below will be passed to the `download` method in the `CustomCloud` class.
$custom_cloud_download_options = [
    YOUR_OPTIONS => YOUR_VALUE_OPTIONS
];

$from_custom_cloud = [
    'cloud' => $custom_cloud,
    'options' => $custom_cloud_download_options
];

$video = $ffmpeg->openFromCloud($from_custom_cloud);
```