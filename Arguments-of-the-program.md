In this repository, LaBGen is provided with a ready-to-use program, able to estimate the stationary background of any video sequence. Since the possibilities of this program are numerous, a long list of options is available. This page aims at explaining the different options and the allowed combinations.

Once the program has been compiled, the following command gives the complete list of available options:

```
$ ./LaBGen-cli --help
```

The syntax used to provide the path of the input video sequence is the same one used by the OpenCV library. Thus, for instance, one can generate a stationary background image for the IBMtest2 sequence of the [SBI dataset](http://sbmi2015.na.icar.cnr.it/SBIdataset.html) [[4](#references)] with *(A, S, N, P) = (MoG Z., 5, 3, 1)* as follows:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -a mog_zivkovic -s 5 -n 3 -p 1
```

One can directly use the default set of parameters with the `-d` option:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -d
```

and the universal set of parameters with the `-u` option and a chosen background subtraction algorithm given with the `-a` option:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -u -a frame_difference
```

The following strings are accepted with the `-a` option: `frame_difference`, `mog_grimson`, `mog_zivkovic`, `pfinder`, `lbp`, `som_adaptive`, `vumeter`, `kde`, `sigma_delta`, `subsense`. Finally, one can observe the processing performed by LaBGen in graphical windows by adding the `-v` option:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -u -a frame_difference -v
```

With this last option, **the processing will be significantly slower** as an estimation of the stationary background is generated after each frame in the corresponding window. Here is an example of the execution of the program with the `-v` option:

![Screenshot](https://github.com/benlaug/labgen/blob/master/.readme/screenshot.png)

By default, all the items to observe are gathered in a unique window. If, for any reason, a graphical window per item is required, one can add the `-l` option along with `-v`:

![Screenshot Split](https://github.com/benlaug/labgen/blob/master/.readme/screenshot-split.png)

It is possible to customize the width and height of an image to visualize. For instance, using the `-w` (to set the width) and `-h` (to set the height) options, one is able to resize each image to display in 400x400:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -u -a frame_difference -v -w 400 -h 400
```

![Screenshot 400x400](https://github.com/benlaug/labgen/blob/master/.readme/screenshot-split-400_400.png)

By adding the `-k` option, the aspect ratio is kept:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -u -a frame_difference -v -w 400 -h 400 -k
```

![Screenshot 400x400 with aspect ratio kept](https://github.com/benlaug/labgen/blob/master/.readme/screenshot-split-400_400-ratio.png)

Note that the `-w`, `-h`, `-k` options cannot be used with split windows (`-l`).

Last but not least, one is able to record the processing in a video file using the MJPEG codec embedded in an AVI container. The `-r` record option takes two parameters. The first one is the path of the recorded video file, the second one (which is optional) is the recording frame rate (set by default to 15 fps). Thus, using the following command, the processing is recorded at 15fps:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -u -a frame_difference -r path_to_recorded_video.avi
```

while the processing is recorded at 26fps using the following one:

```
$ ./LaBGen-cli -i path_to_IBMtest2/IBMtest2_%6d.png -o my_output_path -u -a frame_difference -r path_to_recorded_video.avi 26
```

Note that the `-w` (width), `-h` (height), `-k` (keep aspect ration), and `-r` (record) options cannot be used with split windows (`-l`). It is not mandatory to enable visualization to record a video file. Furthermore, the `-r` (record) option can be combined with the `-w` (width), `-h` (height), and `-k` (keep aspect ration) options.

Finally, one can use the `-t` option to define (in ms) the time to wait between the processing of two frames when the visualization is enabled. This time is given to the `waitKey()` function of OpenCV. Consequently, the option `-t 0` means that you have to press any key to process the next frame. By default, the time is defined to 1 ms.