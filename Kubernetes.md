
## Important points
- kubectl is a command line utility to talk to k8s api server which runs on master

## Kops
- kops is a framework ( a replacement for kubectl ) to create clusteres on cloud like AWS

## Elastic Kubernetes service ( EKS )
- Architecture has two planes, control and worker planes
- control plane is not visible to user


## Installation

- Install kubectl
    - brew install kubectl
- Install minikube
    - brew cask install minikube
- Install virtualbox
    - brew cask install virtualbox

## Quick start
- brew install docker-machine-driver-xhyve
- minukube start --vm-driver=xhyve
- kubectl get nodes
