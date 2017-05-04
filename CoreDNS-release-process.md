We try to keep the CoreDNS releases light weight (I mean it is just slapping a number on the master branch). Currently the process is:

* Create a tracking bug and ping (at least) @miekg, @johnbelamaric and @nwoods3
* Run the current master branch on some production services (CI is a work in progress)
* Create the release notes and blog: <https://blog.coredns.io/2017/05/03/coredns-007-release/>
* Update <https://coredns.io> with the new release as well (we might want to stop doing this, and only update the blog)
* Following the instruction in `Makefile.release` and install the binaries needed and then
* Run `make -f Makefile.release` to release the next version
* Deploy the websites
* Tweet about it