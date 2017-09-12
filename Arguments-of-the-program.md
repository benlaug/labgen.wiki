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

With this last option, the processing will be **significantly** slower as an estimation of the stationary background is generated after each frame in the corresponding window. Here is an example of the execution of the program with the `-v` option:

![Screenshot](https://github.com/benlaug/labgen/blob/master/.readme/screenshot.png)

By default, all the items to observe are gathered in a unique window. If, for any reason, a graphical window per item is required, one can add the `-l` option along with `-v`:

![Screenshot Split](https://github.com/benlaug/labgen/blob/master/.readme/screenshot-split.png)

Finally, one can use the `-w` option to define (in ms) the time to wait between the processing of two frames when the visualization is enabled. This time is given to the `waitKey()` function of OpenCV. Consequently, the option `-w 0` means that you have to press any key to process the next frame. By default, the time is defined to 1 ms.