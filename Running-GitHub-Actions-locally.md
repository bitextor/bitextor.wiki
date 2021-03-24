# GitHub Actions

[GitHub Actions](https://github.com/features/actions) is a powerful mechanism which GitHub released in 2019. It allows us to run tests when we push commits, pull requests are submitted, etc. In the end, is a tool which provides continuous integration and deployment.

If we want to write our own GitHub Action scripts, we will need to create the directory `.github` in our repository (root directory). Once this directory has been created, we will need to create the directory `workflows` which will be inside `.github`, and there is where will reside our GitHub Action scripts. A basic script would be (scripts are YAML files):

```yaml
name: run-tests
on: [push]
jobs:
  build-and-run-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build project
        run: ./build.sh
      - name: Run tests
        run: |
           echo "Running tests"
           ./run-tests.sh
```

We have defined the workflow `run-tests`, which contains the job `build-and-run-tests`, which contains different steps. Workflows are intended to perform different and independent tasks which targets different goals. Jobs are intended to be used when the workflow can be split in independent jobs but with a common meaning; jobs will not be able to share any data since they are executed in different instances (e.g. run tests might be a job and, after tests have been executed and succeeded, deploy the current version might be another job). The last block of execution is the `step`, which allow us to define multiple steps which will be executed sequentially and in the same instance (this is why usually Github Action scripts use almost only steps).

Although is an incredible tool, there is a problem, and it comes when we want to build our own GitHub Action scripts. Those scripts are stored in our repositories code, and are run after the indicated operations (e.g. push, pull request) are executed, what don't allow us to test those scripts before upload them to our repository. In order to solve this problem, different solutions have arisen with the purpose of execute GitHub Actions locally, and one of the most famous project is [act](https://github.com/nektos/act).

## Github Actions locally

We are going to use `act` in order to be able to execute our Github Action scripts locally. `act` uses `docker` to execute the defined workflows and jobs in our scripts, so it is a dependency of `act`.

### Installing act

We will need to first install `docker`, which we can achieve with the following `apt` command:

```bash
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable" # x86 / amd64
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Once `docker` is installed, we can test it is fine running the following commands:

```bash
sudo docker run hello-world
sudo docker run -it ubuntu bash
exit # If last command returned a bash
```

Now, if docker have been correctly installed, we can install `act`:

```bash
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash
```

Check if `act` have been correctly installed:

```bash
act -h && echo "Ok" || echo "Something failed"
```

### Executing act

Once we have installed `act`, we can already execute our Github Actions scripts locally. We will need to go to our Github repository folder or provide the workflows directory path:

```bash
sudo act --workflows ~/bitextor/.github/workflows -C /path/to/my/repository # It will run all the workflows
sudo act --workflows ~/bitextor/.github/workflows/build.yaml # It will only run the workflow "build.yaml" using "." as working directory
```

If we want to get some information about our workflows we can get the list of our defined jobs or even get the dependency graph, which will let us know the order of execution:

```bash
sudo act --workflows ~/bitextor/.github/workflows -l # It will show all the defined jobs of all workflows
sudo act --workflows ~/bitextor/.github/workflows -g # It will show the DAG of all the defined jobs
```

These are the basic rules, but there are others which you can see with the help command:

```bash
act -h
```

### Warnings

You should take into account the following warnings if you are going to use `act`:

* `act` does not execute the scripts exactly the same way which Github does. `act` implements manually multiple functions of Github Actions, so it is possible that neither all the [actions](https://github.com/actions/) are available or all the features, but mostly and general use works really fine.
* `act` uses images which are almost empty, and this is very different from the ones which we are provided when using Github. It is very likely that you will need to install dependencies that will not be very necessary when using Github instead of `act`. One of the necessary dependencies when using `act` is `sudo`.
* `docker` gives us the `root` user directly, but Github Actions do not do the same. Instead, Github Actions use an unprivileged user, so we will need to use `sudo` when necessary. This will not disturb `act` since executing `sudo` when we are `root` makes no difference at all. We will need to use `sudo` in order to make compatible `act` and Github Actions which will avoid to create different scripts.
* Since there are different [actions](https://github.com/actions/) which needs the distribution version and `act` image seems to do not provide it (e.g. <https://github.com/nektos/act/issues/251>), maybe you will need to set some version manually (e.g. <https://github.com/nektos/act/issues/251#issuecomment-706412948>). This might be a temporal issue or might be intentional ([documentation warning](https://github.com/nektos/act#user-content-default-runners-are-intentionally-incomplete)).
