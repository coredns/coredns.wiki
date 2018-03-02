We try to keep the CoreDNS releases light weight (It is just slapping a number on the master branch). Currently the process is:

1. Create a tracking bug and ping (at least) @miekg, @johnbelamaric and @nwoods3
1. Run the current master branch on some production services (CI is a work in progress)
1. Create the release notes and blog: <https://coredns.io/2017/05/03/coredns-007-release/>
  * update data/coredns.toml with the released version
  * send PR to coredns.io's repository.
1. Following the instruction in `Makefile.release` and install the binaries needed and then,
1. Run `make -f Makefile.release` to release the next version.
1. Docker build should happen automatically.
1. Deploy the websites
1. Tweet about it
1. Send mail to mailing list
1. Create issues in coredns/deployment to bring deployment scripts and docs to latest release and update external deployment tools.