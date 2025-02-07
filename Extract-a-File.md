# Extract a File from a Docker Container

If you want to extract a file from a container run this:

```bash
    docker run --rm --entrypoint cat imageName /path/to/file > filename
```
