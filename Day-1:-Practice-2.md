# Challange#1

Modern cryptography involves code, and code involves coding. Of all modern programming languages, Python 3 stands out as ideal for quickly writing cryptographic scripts and attacks. 

Run the attached Python script, and it will output your flag. These flags will usually be in the format `crypto{y0ur_f1rst_fl4g}`

* [Challenge File](https://cryptohack.org/static/challenges/great_snakes_35381fca29d68d8f3f25c9fa0a9026fb.py)
* [Download Python](https://wiki.python.org/moin/BeginnersGuide/Download)
* [Online Python Compiler](https://www.online-python.com/)

# Challenge#2

Several of the challenges are dynamic and require you to talk to our challenge servers over the network. This allows you to perform man-in-the-middle attacks on people trying to communicate or directly attack a vulnerable service. To keep things consistent, our interactive servers always send and receive JSON objects.

Such network communication can be made easy in Python with the pwntools module. This is not part of the Python standard library, so needs to be installed with pip using the command line pip install pwntools.

For this challenge, connect to socket.cryptohack.org on port 11112. Send a JSON object with the key buy and value flag.

Connect at `socket.cryptohack.org 11112`

* [Challenge File](https://cryptohack.org/static/challenges/pwntools_example_72a60ff13df200692898bb14a316ee0b.py)
