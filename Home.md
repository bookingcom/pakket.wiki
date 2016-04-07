Pkt has multiple parts:
* [Build](https://github.com/xsawyerx/pkt/blob/master/lib/Pkt/Builder.pm): builds artifact files.
* [Bundle](https://github.com/xsawyerx/pkt/blob/master/lib/Pkt/Bundler.pm): creates files from them. (This should be optional.)
* Distribution: copy over built packages to a repository (an HTTP mirror, an FTP, Git?).
* Installation: effectively unpacking a bundle file and copying the files over.
* Running: configuring environment variables.