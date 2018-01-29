# fm_transmitter

Use Raspberry Pi as FM transmitter. Works on any RaspberryPi board.

## How to use it

To compile this project use commands below:
```
sudo apt-get install make gcc g++
make
``` 

Then you can use it by typing:
```
sudo ./fm_transmitter [-f frequency] [-r] filename
```

### WAVE Files
You can open WAVE (.wav) files or read audio data from stdin, i.e.:
```
sox star_wars.wav -r 22050 -c 1 -b 16 -t wav - | sudo ./fm_transmitter -f 100.6 -
```

### USB sound-card
To use a USB sound-card type this:
```
arecord -D hw:1,0 -c1 -d 0 -r 22050 -f S16_LE | sudo ./fm_transmitter -f 100.6 -
```
Some devices have problems with this command (there is a warning in the terminal like ``` buffer overflow ``` and after a few seconds - the transmitting gets slow and will stop), then you can use the following:
```
arecord -D plughw:1,0 -c1 -d 0 -r 22050 -f S16_LE | sudo ./fm_transmitter -f 100.6 -
```

## Law
Please keep in mind that transmitting on certain frequencies without special permissions may be illegal in your country.

## New features

* works on RPi 1, 2 and 3
* reads mono and stereo files
* reads data from stdin
* based on threads

## **Developed by **[Mohammad AlYasfo](https://www.facebook.com/MohammadYasfo)