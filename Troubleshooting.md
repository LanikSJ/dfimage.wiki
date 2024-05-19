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