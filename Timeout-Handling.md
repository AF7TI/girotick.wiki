Passing timeout to urllib.request.urlopen prevents hung threads:

`>>> with urllib.request.urlopen('http://lgdc.uml.edu/common/DIDBGetValues?ursiCode=AT138&charName=MUFD,hmF2,TEC,scaleF2,hF2,hmF1,hmE,foF2,foF1,foE,foEs,fbEs,yF1,hE,yF2&DMUF=3000&fromDate=2019-02-05T19:40:37&toDate=2019-02-05T20:05:37', timeout=.005) as conn:`
`...     pagecontent = conn.read()`
`... `
`Traceback (most recent call last):`
  `File "/usr/lib64/python3.7/urllib/request.py", line 1317, in do_open`
    `encode_chunked=req.has_header('Transfer-encoding'))`
  `File "/usr/lib64/python3.7/http/client.py", line 1229, in request`
    `self._send_request(method, url, body, headers, encode_chunked)`
  `File "/usr/lib64/python3.7/http/client.py", line 1275, in _send_request`
    `self.endheaders(body, encode_chunked=encode_chunked)`
  `File "/usr/lib64/python3.7/http/client.py", line 1224, in endheaders`
    `self._send_output(message_body, encode_chunked=encode_chunked)`
  `File "/usr/lib64/python3.7/http/client.py", line 1016, in _send_output`
    `self.send(msg)`
  `File "/usr/lib64/python3.7/http/client.py", line 956, in send`
    `self.connect()`
  `File "/usr/lib64/python3.7/http/client.py", line 928, in connect`
    `(self.host,self.port), self.timeout, self.source_address)`
  `File "/usr/lib64/python3.7/socket.py", line 727, in create_connection`
    `raise err`
  `File "/usr/lib64/python3.7/socket.py", line 716, in create_connection`
    `sock.connect(sa)`
`socket.timeout: timed out`

`During handling of the above exception, another exception occurred:`

`Traceback (most recent call last):`
  `File "<stdin>", line 1, in <module>`
  `File "/usr/lib64/python3.7/urllib/request.py", line 222, in urlopen`
    `return opener.open(url, data, timeout)`
  `File "/usr/lib64/python3.7/urllib/request.py", line 525, in open`
    `response = self._open(req, data)`
  `File "/usr/lib64/python3.7/urllib/request.py", line 543, in _open`
    `'_open', req)`
  `File "/usr/lib64/python3.7/urllib/request.py", line 503, in _call_chain`
    `result = func(*args)`
  `File "/usr/lib64/python3.7/urllib/request.py", line 1345, in http_open`
    `return self.do_open(http.client.HTTPConnection, req)`
  `File "/usr/lib64/python3.7/urllib/request.py", line 1319, in do_open`
    `raise URLError(err)`
`urllib.error.URLError: <urlopen error timed out>`
