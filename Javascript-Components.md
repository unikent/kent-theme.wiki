## Video

### Video launcher

The video launcher can be used to launch a video in a modal popup by simple providing a link to the video source. Here is an example of the markup needed to generate video launcher:

		<div class="media-wrap video-launcher" data-src="../media/video/video-research-student.mp4" data-transcript="transcript.txt">
			<img class="card-img-bottom" src="../media/images/sea-turtle.jpg">
		</div>

As seen above, data attributed can be used to pass data to the video launcher as is required. The supported attributes are:
 * `data-src` - this specifies the source of the video. The video launcher has support for youtube videos. It can however also be a direct link to a video file.
 * `data-transcript` - this specifies a path to a transcript file for accessibility purposes.
 * `data-controls` - this specifies whether or not controls should be shown. Set to `true` (default) or `false`.
 * `data-mode` - this specifies how the launcher launches the video. Supported options are `inline` and `modal` (default).
 * `data-modal-at` - this specifies the minimam breakpoint at which the `mode` (above) will be forced into a `modal`. It defaults to `xs`.