the Python script pyDelay/simple_dir.py is used to process the raw audio from the 7-channel mic array.

# Setup

These scripts were developed against Python 3.7

## Win 10

* `cd pyDelay`
* `python -m venv venv`
* `venv\Scripts\activate.bat`
* `pip install -r requirements.txt`

## OSX

* `cd pyDelay`
* `python3 -m venv venv`
* `source venv/bin/activate`
* `pip install -r requirements.txt`

### Requirements

`pip install -r requirements.txt` should install everything you need, but for the sake of completeness, dependencies will be listed here

* SoundCard `pip install SoundCard` (v0.3.3)
* SciPy `pip install scipy` (v1.3.1)
* Matplotlib `pip install matplotlib==3.0` (v3.0.0)
* websocket-client `pip install websocket-client` (v0.56.0)
* pySpacebrew (from https://github.com/spacebrew/pyspacebrew, included in repo)
* parabolic (from a gist, included in repo)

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