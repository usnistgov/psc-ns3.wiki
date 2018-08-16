# Repository structure

The repository branches are organized as follows:
* master: copy of ns3-dev (https://github.com/nsnam/ns-3-dev-git). This branch will be updated whenever a new release of this repository is performed. This is simply to facilitate comparison between branches.
* psc-dev: development (public) version of the public safety communication models. Contributors can perform pull requests for new features and/or bug patches, and submit issues.
* psc-X.Y: specific release of the code. Users can submit issues and bugs will be fixed whenever possible. However, we will not accept pull requests for new features on those branches.
- d2d-ns-3.22: original code that included Long Term Evolution (LTE) device-to-device extensions 