# wavelet

http://gwyddion.net/documentation/user-guide-en/wavelet-transform.html 

* time series: disregards frequency, looks at only time
* fourier: disregards time only looks at frequency
* wavelet: mix of both, lost of time information, lose some frequency information
  * first get small time window 
	--> to get high frequency
	--> high frequency localized in time but frequency not exactly sure
	--> can tell all the times when there was high frequency but not sure what were those frequencies
	--> now take those high frequency out
  * in the remaining frequencies increase time window.
	--> lose little bit of time but get more info on frequency
  * continue until the window is big enough to capture all remaining frequencies but not time

## wavelet transform
* getting trendy in last few decades
* wavelet transform is similar to fourier transform with different merit function
* fourier decomposes the signal into sines and cosines, localized in fourier space
* wavelet transform uses functions that are localized in real and fourier space
   * it is inifite set of various transforms depending on merit functio  used for its y represencomputation.
   * used in different situation and applications

## discrete wavelet transform (DWT)
* returns data vector of same length as the input.
* many data in this vector almost zero
   * coz it decomposes such a signal to a same or lower number of wavelet coefficient spectrum as is the number of signal data points
   * no redundant information so good for signal processing and compression
* implemented using discrete set of wavelet scales and translations obeying some defined rules
* DWT decomposes signal into mutually orthogonal wavelets
* discrete time series also called discrete-time continuous wavelet transform
* wavelets can be constructed from scaling function which describes its scaling properties
   * scaling function must be orthogonal to its discrete translation
   * large scale factor: low frequency
   * small scale factor: high frequency
* application: denoising (remove noise from picture), compression

eg:
Time series: 5     10     12     6     3     3
Average	       7.5            9           3
(Trend)
Difference    -2.5            3           0 
(fluctuation)

Time series <--> trend and fluctuation
[5, 10, 12, 6, 3, 3 ...] <--> [7.5, 9, 3 ...] [-2.5, 3, 0]
Can always get back original time series from trend and fluctuation

now take average and decompose again and again --> wavelet transform
if difference is decomposed then it is called wavelet packet transform

* use only average to represent the signal: compression
  * if average adequately represents original signal
  * lossy compression: jpeg, mp3

## continuous wavelet transform (CWT)
* returns an array one dimension larger than the input data.
* for 1D data we obtain an image of time-frequency plane.
* signal frequencies evolution can be seen in the duration of signal 
   * can be compared to other signal spectra
* non-orthogonal set of wavelets is used
* data is highly correlated
* big redundancy
* application: time frequency analysis, filtering of time localization frequency component
