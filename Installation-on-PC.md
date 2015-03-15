# WeIO Installation on PC

## Install Python prerequisites

  N.B. Python version used is 2.7

Python requirements for WeIO are following:
```bash
drasko@Lenin:~/weio$ cat requirements.txt 
tornado
sockjs-tornado
pyserial
futures
```

Use `pip` to install them, and this can be done in one go:
```bash
pip install -r requirements.txt
```

## Clone the repo
```bash
git clone https://github.com/nodesign/weio.git
```

## Go to WeIO dir
```bash
cd weio
```

## We Use Barnch `next` for Development
```bash
git checkout -b next remotes/origin/next
```

## Change `config.weio`
Replace the line
```json
"first_time_run": "NO"
```
with
```json
"first_time_run": "YES"
```

## Run the server
```bash
python weioServer.py
```

## See in browser

Point the browser to: [http://localhost:8080](http://localhost:8080)