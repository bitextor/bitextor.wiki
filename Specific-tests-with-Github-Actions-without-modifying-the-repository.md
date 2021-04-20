Sometimes we need to run specific tests, and those tests usually need some modifications. In order to run tests modifying code but letting the repository unmodified, we may use Github Actions + conda. We have some scripts to automatically create a new conda build in the `conda-build` directory, and in order to run specific tests without modifying the repository, we are going to use them to create a new build, insert the new changes, upload the new build and run tests through Github Actions.

The steps to follow are:
1. Download the repository and the submodules:
```bash
git clone --recurse-submodules https://github.com/bitextor/bitextor.git
```
2. Make all the changes you want to test.
3. Modify `conda-build/meta.yaml` in order to change the build path (optionally, you can change the build string):
```yaml
source:
  - git_url: https://github.com/bitextor/bitextor/
    git_branch: master
    folder: "bitextor"

build:
  string: {{ environ.get('OWN_GIT_BUILD_STR') }}
```
To:
```yaml
source:
  - path: ../ # This path might be other Bitextor root installation
    folder: bitextor

build:
  string: verbose_debug_name # Build name. Optional change
```
4. Create the new build:
```bash
./make_conda_build.sh -e bitextor-build-tests
```
5. Upload the new build:
```bash
conda activate bitextor-build-tests
conda install -y anaconda-client
anaconda upload "$CONDA_PREFIX/conda-bld/linux-64/bitextor-*.tar.bz2"
```
6. Trigger Githut Actions tests (concretely, we have ready the workflow 'condaIntensiveTests'):
```bash
#
# Modify the following variables according to your values!
#
GIT_EMAIL="YOUR_GIT_EMAIL"
GIT_PAT="YOUR_GIT_PERSONAL_ACCESS_TOKEN"
CONDA_BUILD_STR="verbose_debug_name" # Same value that 'build: string:' in 'conda-build/meta.yaml'

curl -u "${GIT_EMAIL}:${GIT_PAT}" -X POST -H "Accept: application/vnd.github.v3+json" \
    https://api.github.com/repos/bitextor/bitextor/actions/workflows/condaIntensiveTests.yaml/dispatches \
    -d '{"ref":"master","inputs":{"conda_version":"8", "conda_build": "'${CONDA_BUILD_STR}'"}}'
```
7. Once you have finished with the tests, remove the build (unless you want to keep it):
```bash
anaconda remove "bitextor/bitextor/8/linux-64/bitextor-8-${CONDA_BUILD_STR}.tar.bz2"
```