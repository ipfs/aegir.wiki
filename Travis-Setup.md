## Add CI to your repo
### Fix line endings in Windows   

> You will probably only need this if in your tests you compare file contents or file CIDs. If you **don't do those things** just add the `* text=auto` part.

Create a .gitattributes file with the following content:
```
* text=auto
test/fixtures/** text eol=lf
# add more like the line above as needed
```
  
### Activate Travis
Create a file named .travis.yml with the following content:

```yaml
language: node_js
cache: npm
stages:
  - check
  - test
  - cov

node_js:
  - '12'
  - '10'

os:
  - linux
  - osx
  - windows

script: npx nyc -s npm run test:node -- --bail
after_success: npx nyc report --reporter=text-lcov > coverage.lcov && npx codecov

jobs:
  include:
    - stage: check
      script:
        - npx aegir commitlint --travis
        - npx aegir dep-check
        - npm run lint

    - stage: test
      name: chrome
      addons:
        chrome: stable
      script: npx aegir test -t browser -t webworker

    - stage: test
      name: firefox
      addons:
        firefox: latest
      script: npx aegir test -t browser -t webworker -- --browsers FirefoxHeadless
    
    - stage: test
      name: electron-main
      os: osx
      script:
        - npx aegir test -t electron-main --bail
    
    - stage: test
      name: electron-renderer
      os: osx
      script:
        - npx aegir test -t electron-renderer --bail

notifications:
  email: false

```
To add a CI badge to your README use :

```yaml
[![Travis CI](https://flat.badgen.net/travis/ipfs/aegir)](https://travis-ci.com/ipfs/aegir)
```

### Troubleshooting Windows jobs

#### Caches timeout   

If you get something like this 
<img width="1082" alt="screenshot 2019-02-12 at 12 52 10" src="https://user-images.githubusercontent.com/314190/52636718-4f934f80-2ec5-11e9-9b8d-2d368ec4cf4a.png">
Clean the caches for that repo/branch and restart.

#### Secrets problem

<img width="1062" alt="screenshot 2019-02-13 at 16 08 22" src="https://user-images.githubusercontent.com/314190/52725701-9eb2b080-2fa9-11e9-9508-2bd00ad31062.png">

If your build stops in the  `nvs add 10` step you probably have secrets (ENV vars) in your Travis config and Windows doesn't work with secrets. You must delete all the secrets to make it works.

<img width="1082" alt="screenshot 2019-02-13 at 16 06 56" src="https://user-images.githubusercontent.com/314190/52725628-7f1b8800-2fa9-11e9-995a-39341a3c7785.png">

#### Allow failure on windows
add the following 
```yaml
matrix:
  fast_finish: true
  allow_failures:
    - os: windows
```
before this line https://github.com/libp2p/js-libp2p/blob/master/.travis.yml#L14