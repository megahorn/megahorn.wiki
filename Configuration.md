Please written in JSON format.

## Example

```js
{
  "working_dir": "", // path of the command to run. by default, this is current working directory.
  "env": {           // environments of the process.
    "KEY": "VALUE"
  },
  "stdout": { ... }, // Driver configurations for stdout.
  "stderr": { ... }  // Driver configurations for stderr.
}
```

## Driver configure

The driver configuration's format is `{ "driver name": { /* driver options */ }`.

### Available Drivers

See [[Drivers]] page.