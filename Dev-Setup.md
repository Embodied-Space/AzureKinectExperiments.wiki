the Python script pyDelay/simple_dir.py is used to process the raw audio from the 7-channel mic array.

# Setup

These scripts were developed and tested against Python 3.7 on a Windows 10 computer

* `cd pyDelay`
* `python -m venv venv`
* `venv\Scripts\activate.bat`
* `pip install -r requirements.txt`

# Running

* First launch a Spacebrew server locally. 
  - I like using https://github.com/spacebrew/desktop
  - https://github.com/Spacebrew/spacebrew is better documented
    * if using this version, the admin interface is accessible at http://localhost:9000
* Start a web server in the pyDelay directory
  - `python -m http.server`
* Open http://localhost:8000/viz.html
* start `python simple_dir.py`
* using the Spacebrew admin interface, connect `000` -> `red`, `060` -> `green`, `120` -> `blue`
  - to add routes in Spacebrew, it is a click-click interaction, not a click-drag. So you click on the publisher, then click on the subscriber.
* __Clap/Snap in celebration and watch half the arrows align!__

# What am I looking at?

* I cross-correlate the audio using opposite pairs, so mics 1 vs 4, 2 vs 5, and 3 vs 6
* I think of these pairs as being aligned to 0°, 60°, and 120° respectively
* When computing the direction of the sound relative to the microphone pair, we get a magnitude for the angular offset, but no understanding of whether the angular offset is to the left or right (or even above/below!)
* There is probably a smart math-y way to take those three "cones of possibility" and resolve it to a single vector, but in the interest of time I just show the arrows for both +magnitude and -magnitude.
* Whichever triplet of arrows lines up (or are fairly close to each other) is the highest-confidence source for the sound.