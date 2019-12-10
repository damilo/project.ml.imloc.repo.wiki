# Image
- based on tensorflow/tensorflow:1.15-py3
- additinal py packages installed via imloc.req.txt

# Issues
The jupyter kernel is dying after reading all train samples (100'000 samples in total).
First thought was a broken image and thus a new one has been created - the issue still remains.
Next try was to increase Docker memory to 4 GiB - failed, issue still remains.
What to do?