# Troubleshooting Common Issues

These are some of the more common issues encountered.  As new ones come up they'll be added here.

## TypeError: 'NoneType' object is not subscriptable

```shell
docker run -v /var/run/docker.sock:/var/run/docker.sock laniksj/dfimage:latest container:tag
```

Error:

```python
Traceback (most recent call last):
  File "/app/entrypoint.py", line 126, in <module>
    __main__ = MainObj()
               ^^^^^^^^^
  File "/app/entrypoint.py", line 23, in __init__
    self._get_layers_with_images()
  File "/app/entrypoint.py", line 69, in _get_layers_with_images
    self.layers_with_images[last_layer_id] = i["RepoTags"][0]
                                             ~~~~~~~~~~~~~^^^
TypeError: 'NoneType' object is not subscriptable
```

Explanation:

This happens when the docker image hasn't been downloaded yet.

```shell
docker pull container:tag
```

Then run `dfimage`

## TypeError: argument of type 'NoneType' is not iterable

```shell
docker pull factoriotools/factorio
dfimage factoriotools/factorio
```

or

```shell
docker pull ghcr.io/laniksj/dfimage
dfimage ghcr.io/laniksj/dfimage
```

Error:

```python
Traceback (most recent call last):
  File "/root/entrypoint.py", line 57, in
    main = MainObj()
  File "/root/entrypoint.py", line 16, in init
    self._get_image(argv[-1])
  File "/root/entrypoint.py", line 29, in _get_image
    if repo_tag in i['RepoTags']:
TypeError: argument of type 'NoneType' is not iterable
```

Explanation:

The image tag isn't being passed run `dfimage` with `container:tag` parameter.

```shell
docker pull factoriotools/factorio
dfimage factoriotools/factorio:latest
```

or

```shell
docker pull ghcr.io/laniksj/dfimage
dfimage ghcr.io/laniksj/dfimage:latest
```
