This is ongoing documentation resulting from reverse-engineering the PiCloud/Multyvac API by examination of the [multyvac](https://pypi.python.org/pypi/multyvac/0.5.0) client.

# Authentication

Multyvac uses HTTP basic authentication using an API key identifier and API key as credentials. These may be specified in the client with:

```python
multyvac.config.set_key(api_key='username',
                        api_secret_key='1234567',
                        api_url='https://api.cloudpi.pe/v1')
```

# Error Handling

If a server-side error occurs during a call, errors are returned in the resulting JSON structure:

```javascript
{
  "error": {
    "code": "", // An internal identifier for the error.
    "message": "", // Human-readable description of what screwed up.
    "hint": "", // (optional) Hint describing possible corrective action.
    "retry": false // (optional) If true, indicate that the call may be safely retried.
  }
}
```

# Routes

## Job: Submit

`POST /job`

*Request payload*

```javascript
{
  "jobs": [{
    "cmd": "string", // The shell command to execute.
    "name": "string", // The string name to give the job. (default: null)
    "core": "c1", // The core to use. (default: "c1")
    "multicore": 1, // The number of cores to assign to the job. (default: 1)
    "profile": "", // Not implemented.
    "restartable": true, // If the job fails from external causes, can it be restarted?
    "depends_on": "", // Not implemented.
    "tags": {"arbitrary": "values"}, // Dictionary of arbitrary job metadata. 
    "layer": [{"name": "container"}], // The name of the layer to use. We can likely map this to a Docker image.
    "vol": [{"name": "/path1"}, {"name": "/path2"}], // List of volumes to mount.
    "env": {"WAT": "WAT"}, // Dictionary of any environment variables that should be set in the shell.
    "result_source": "stdout", // Source of the result: "stdout" by default, may be "file:{path}"
    "result_type": "binary", // Format of the job's result. "binary" means multivacs can't interpret its contents. "pickle" means a pickled Python object.
    "max_runtime": 123, // Maximum lifetime (in minutes) of the job
    "stdin": "base64-encoded" // Standard input that should be piped into the job
  }]
}
```

Omit null entries from the map entirely. When used to submit a Python job, the following values are used:

 * A *volume* called `/pymodules` is used to store any imported modules used by the job.
 * *stdin* is set to a pickled tuple of the function call: `(f, args, kwargs)`.
 * *result_source* is set to `file:/tmp/.result`
 * *result_type* is set to `"pickle"`
 * `PYTHONPATH` is added to *env* if one isn't provided, adding at least `pymodules`.
 * *tags* is bootstrapped to at contain at least `"fname"` mapped to the name of the function, elided with "..." if it's longer than 100 characters.
 * *cmd* is set to `python -m multivacinit.pybootstrap`.

*Response*

```javascript
{
  "jids": [1, 2, 3] // List of job IDs
}
```

## Job: List

This request is also used to update the status of an individual job, by providing a single job ID.

`GET  /job`

*Request parameters*

 * `jid`: Job ID or list of job IDs
 * `name`: Job name or list of job names
 * `limit`: Maximum number of jobs to return
 * `before`: Only jobs created before this jid are returned
 * `after`: Only jobs created after this jid are returned
 * `status`: Only jobs with this status or statuses are returned

*Response*

All of the result fields may be omitted based on the job's current state. `stdout` and `stderr` are updated in real-time.

```javascript
{
  "jobs": [{
    "started_at": "2014-01-02 16:17:18.000",
    "finished_at": "2014-01-02 16:17:18.000",
    "created_at": "2014-01-02 16:17:18.000",
    "status": "", // Job status: "waiting", "queued", "processing"; "done", "error", "killed", "stalled"
    "result": "", // Job result, base64-encoded
    "return_code": "",
    "runtime": 123,
    "queue_delay": 123,
    "overhead_delay": 123,
    "collected": {
      "cputime_user": 123,
      "cputime_system": 123,
      "memory_failcnt": 123,
      "memory_max_usage": 123,
      "ports": 123,
    },
    "stderr": "",
    "stdout": "",

    // Same as job submission
    "cmd": "string",
    "core": "c1",
    "multicore": 1,
    "tags": {},
    "result_type": "binary",
    "max_runtime": 123,
  }]
}
```

## Job: Kill

`POST /job/kill`

*Request payload*

```javascript
{
  "jid": 1234
}
```

*Response payload*

```javascript
{
  "status": "ok"
}
```

## Job: Kill All

`POST /job/kill_all`

*No request body is necessary.*

*Response payload*

```javascript
{
  "status": "ok"
}
```

## Job: Queue Stats

`GET /job/queue_stats`

*No request parameters are accepted.*

*Response payload*

```javascript
{
  "stats": {
    // "A dict that shows the number of jobs that are queued and processing."
  }
}
```

## Job: Invoice

`GET /invoice/{account}`

*No request parameters are accepted.*

*Response payload*

> Returns a dict that shows the number of jobs that are queued and processing.

## Volume: Create

`POST /volume`

*Request payload*

```javascript
{
  "name": "crap", // Identifier for the volume. Must not already exist.
  "mount_path": "/path", // Path in the container's filesystem to connect this volume.
  "mount_type": "bind", // Only "bind" is supported. (optional)
  "description": "my things" // Description of this volume. (optional)
}
```

*Response payload*

```javascript
{
  "status": "ok"
}
```

## Volume: List

`GET /volume`

*Request parameters*

 * `name`: String, or list of strings, to filter results. (optional)

*Response payload*

```javascript
{
  "volumes": [{
    "name": "junkdrawer",
    "created_at": "2014-01-02 16:17:18.000",
    "mount_path": "/path",
    "mount_type": "bind",
    "size": 1234,
    "description": "odds and ends",
  }]
}
```

## Volume: Mkdir

`PUT /volume/{name}/mkdir`

*Request payload*

```javascript
{
  "path": "{path}"
}
```

*Response payload*

```javascript
{
  "status": "ok"
}
```

## Volume: Put Contents

`PUT /volume/{name}`

*Request payload*

File contents and target paths are uploaded as multipart/form-data.

```javascript
{
  "file_mode": "0755" // Destination file mode in octal
}
```

*Response payload*

```javascript
{
  "status": "ok"
}
```

## Volume: Get Contents

`GET /volume/{name}`

"Get Contents" returns the metadata and content of a file.

*Request parameters*

 * `path` - Path of the file to retrieve from this volume.

*Response payload*

```javascript
{
  "files": [{
    "contents": "base64 encoded"
  }]
}
```

## Volume: ls

`GET /volume/{name}/ls`

*Request parameters*

 * `path` Path to a directory within the volume.

*Response payload*

```javascript
{
  "ls": [{
    "path": "/path", // Full path to this element
    "mode": "0755", // Octal mode string
    "size": 12345, // Filesize in bytes
    "type": "f", // Type of element (file "f" or directory "d")
  }]
}
```

## Volume: rm

`POST /volume/{name}/rm`

*Request parameters*

 * `path` Relative path in the volume to delete.

*Response payload*

```javascript
{
  "status": "ok"
}
```

# Synchronization

`sync_up` and `sync_down` work by using the Job API to launch a process that mounts the named volume and runs a Python job on the server - the full command is `python /usr/local/lib/python2.7/dist-packages/multyvacinit/sync.py`. The multivac client then uses regular old `rsync` against that job's port.