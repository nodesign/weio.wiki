### Install Python prerequisites
`pip install tornado`

`pip install sockjs-tornado`

`pip install pyserial`

### Clone the repo
`git clone https://github.com/nodesign/weio.git`

### Go to WeIO dir
`cd weio`

### Change `config.weio`
Replace the line
`"first_time_run": "NO"`
with
`"first_time_run": "YES"`

### Run the server
`python weioServer.py`

### See in browser
Point the browser to:
`http://localhost:8080`/
