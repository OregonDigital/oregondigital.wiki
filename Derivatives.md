

## Force Generate Derivatives

### From console 

This can be useful for seeing some errors that don't register in Resque's Failed listing.
Long-running derivatives jobs could lead to shell timeouts.

```ruby
item = ActiveFedora::Base.find(pid)
item.create_derivatives
```

### Using Resque and workers

From Rails console:
```ruby
Resque.enqueue(CreateDerivativesJob, pid)
```

## PDFs


## Videos

1. video extracted from content datastream in Fedora, saved to `tmp/`
1. ffmpeg is run on video, to create 320x240 mp4
```bash
ffmpeg  -i "/usr/local/railsuser/tmp/workers/oregondigital:rn301143j-content.020201207-26311-1unkjsh.mp4" -s 320x240 -vcodec libx264 -acodec libfdk_aac -g 30 -b:v 345k -ac 2 -ab 96k -ar 44100 -v 0 -nostats -y /oregondigital/media/video/j/3/oregondigital-rn301143j.mp4
```
3. thumbnail is extracted from `mp4` file, saved to `/media/thumbnails`

### Troubleshooting
* If item show page displays video player but no thumbnail loads or no video plays, confirm the derivative video created successfully. There is no check that the file exists before trying to load the player.