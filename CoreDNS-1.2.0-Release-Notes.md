We have bumped the version to 1.2.0 because we are deprecating:

* the *reverse* plugin has been removed.
* the `google_https` protocol has been removed from the *proxy* plugin.
* the `-log` command line flag.

The Docker image is now build using a multistage build. This means the final image is based on `scratch` *and* all architectures now have certificates in the image.

This is also a heads up that in the next release the current *etcd* plugin will be replaced by a new plugin that supports etcd3, see this [pull request](https://github.com/coredns/coredns/pull/1702).

# Plugins

* *file* now always queries local zones when trying to find a CNAME target.
* *log* will now always log in seconds (not micro, or milliseconds).
* *forward* erases expired connection after some time.