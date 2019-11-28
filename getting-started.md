This is a getting started guide for people who don't know anything about http such as myself

* If you just try to run your browser (for example chromium) on index.html you'll get errors along the lines of _Access to [something] at [some file path] has been blocked by CORS policy_
* you need to run a web server in the directory to get around this
```bash
git clone https://github.com/jamesmgittins/incremancer.git
cd incremancer
python3 -m http.server || python2 -m SimpleHTTPServer
```

The default port for the web server is 8000, so go there:

```bash
chromium-browser 'http://127.0.0.1:8000'
```