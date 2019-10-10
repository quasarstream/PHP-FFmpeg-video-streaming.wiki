A format can also extend `FFMpeg\Format\ProgressableInterface` to get realtime information about the transcoding. 

``` php
$format = new Streaming\Format\HEVC();
$current_percentage = 0;

$format->on('progress', function ($video, $format, $percentage) use (&$current_percentage) {
    $percentage = intval($percentage);
    if ($current_percentage !== $percentage) {
        // You can update a field in your database or log it into a file
        // You can also create a socket connection and show the progress to users
        echo sprintf("\r Transcoding... (%s%%)[%s%s]", $percentage, str_repeat('#', $percentage), str_repeat('-', (99 - $percentage)));
        $current_percentage = $percentage;
    }
});

$video->DASH()
    ->setFormat($format)
    ->autoGenerateRepresentations()
    ->setAdaption('id=0,streams=v id=1,streams=a')
    ->save();
```
HLS Transcoding:
``` php
$format = new Streaming\Format\X264();
$current_percentage = 0;

$format->on('progress', function ($video, $format, $percentage) use (&$current_percentage) {
    $percentage = intval($percentage);
    if ($current_percentage !== $percentage) {
        echo sprintf("\r Transcoding... (%s%%)[%s%s]", $percentage, str_repeat('#', $percentage), str_repeat('-', (99 - $percentage)));
        $current_percentage = $percentage;
    }
});

$video->HLS()
    ->setFormat($format)
    ->setTsSubDirectory('ts_files')
    ->setHlsBaseUrl('https://bucket.s3-us-west-1.amazonaws.com/videos')
    ->autoGenerateRepresentations([240, 144], [200, 100]) // You can also set the kilo bite rate of each video
    ->save('/var/www/media/videos/dash/test.m3u8');
```

### Output From a Terminal:
![transcoding](https://github.com/aminyazdanpanah/PHP-FFmpeg-video-streaming/blob/master/docs/transcoding.gif?raw=true "transcoding" )

See **[Formats](https://github.com/PHP-FFMpeg/PHP-FFMpeg#formats)** for more information.